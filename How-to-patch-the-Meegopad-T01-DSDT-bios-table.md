# How to patch the Meegopad T01 DSDT bios table:

### Notes:

* This will void all warranties .
* Windows activation is very likely to break following this .
* This guide follows up on [Paul Kendall's post](https://pkendall64.wordpress.com/2015/05/01/meegopad-t01-hdmi-audio-success/) but works directly on the bios rom . Pros and cons are left to the reader's discretion .
* Under Device Manager, windows will now show HAD0F28 as an unrecognized device .
* Originally, this procedure was done using linux and tools the likes of [radare2](http://www.radare.org/) and [uefi-firmware-parser](https://github.com/theopolis/uefi-firmware-parser) .

### Prerequisites:

* 1.8v SPI Programmer + SOIC8 Clip .
* HxD Hex Editor .
* AMI Aptio UEFI MMTool v5.0.0.7 .
* [DSDTEditor](http://olarila.com/forum/viewtopic.php?f=7&t=62) requires Java .
* [iasl](https://acpica.org/sites/acpica/files/iasl-win-20150619.zip) .
* [UEFITool 0.21.5](https://github.com/LongSoft/UEFITool/releases) .
* [EMBEDDED_OEM_BIOS_DUMP.bin](http://freaktab.com/forum/tv-player-support/intel-based-tv-players/meegopad-tv-player/24341-guide-enable-meegopad-auto-power-on) from freaktab.com' stewartie4 .

### Deployment:

* (extract and place * -> so that the file path will look like: *) .
1. DSDTEditor_Linux_Windows.zip -> C:\bios_DSDT_workspace\DSDTEditor\DSDTParser.jar .
2. iasl-win-20150619.zip -> C:\bios_DSDT_workspace\DSDTEditor\iasl.exe (DSDTEditor comes with an older compiler needing updating) .
3. -> C:\bios_DSDT_workspace\MMTool.exe .
4. UEFITool_0.21.5_win.zip -> C:\bios_DSDT_workspace\UEFITool.exe .
5. -> C:\bios_DSDT_workspace\EMBEDDED_OEM_BIOS_DUMP.bin .
6. Install HxD .

### Steps:

* Be sure to test read\write using the spi flash programmer on a separate machine.
1. MMTool -> Load EMBEDDED_OEM_BIOS_DUMP.bin -> Create report .
    + This will create C:\bios_DSDT_workspace\EMBEDDED_OEM_BIOS_DUMP.rpt .
2. Open EMBEDDED_OEM_BIOS_DUMP.bin with HxD .
3. Search for the string DSDT; Note the location .
    + Should be 0x5A2B50 .
4. Note the DSDT**** value in hex (0x44534454********) .
    + So, 0x4453445463E40000. Note 0x63E40000 is a 32bit little endian integer so the table length is actually E463h \ 58467dec bytes long .
4. Open EMBEDDED_OEM_BIOS_DUMP.rpt with notepad .
5. Looking at Location column, note the module that holds the table .
    + Should be |129|               |7E374E25-8E01-4FEE-87F2-390C23C606CD|005A2628|01142F|FRFM| .
6. Open EMBEDDED_OEM_BIOS_DUMP.bin with UEFITool .
7. Search for the header GUID (7E374E25-8E01-4FEE-87F2-390C23C606CD) and expand the raw section branch .
8. Look for the section with the a body size that matches the DSDT's length you've previously noted .
    + So, you're looking for "Body size: E463h (58467)" .
9. Right click the section and extract as is...  Name it C:\bios_DSDT_workspace\dsdt_section.dump
10. Open dsdt_section.dump with HxD .  The DSDT table should follow an 4h section header composed of 2h little endian integer indicating the full section length and a 2h section type .  Obviously, the section header's is 4h larger then the DSDT's own length .
    + Should be 0x67E40019 where by the section is E464h long and of type 19h .
    + Including the DSDT header: 0x67E40019 0x44534454 0x63E40000 .
11. Edit -> Select block... And select the DSDT table .
    + So, the start-offset should start after section header: 4 .
    + And the length should be: E463 .
12. Copy the block to a new file named C:\bios_DSDT_workspace\dsdt.aml .
It was also possible to just delete the header since there's no footer .
13. Open dsdt.aml with DSDTEditor .
14. File -> Save DSL as...  dsdt.dsl .
15. Find (Left click the text area and Ctrl+F to open the search text box) HAD0F28 .
    + You should have found: "Name (_HID, "HAD0F28" /* Intel HDMI Audio Driver */)  // _HID: Hardware ID" .
16. Change the method to always return 0x0F instead of the condition .
    + So, before:

    ```AML
    Method (_STA, 0, NotSerialized)  // _STA: Status
    {
        If ((OSSL & 0x80))
        {
            Return (0x0F)
        }
        Return (Zero)
    }
    ```

    + And, after:

    ```AML
    Method (_STA, 0, NotSerialized)  // _STA: Status
    {
        Return (Zero)
    }
    ```

17. File -> Save DSL as... dsdt_fix.dsl .
18. IASL -> Compile .
    + There shouldn't be errors. Close the popup without clicking Fix just the same .
19. IASL -> Save AML as... dsdt_fix.aml .
    + This is the corrected dsdt table matching the bios. You can already test it with both linux and windows using a boot flag. Carelessly, we'll proceed forward with permanently injecting it into the bios .
20. Open dsdt_fix.aml with HxD. Note the new length of the DSDT .
    + Should be: 0x40E4 so E440h .
21. Insert a new section header of the same type and make sure to correct the length .
    + Should be 0x44E40019 .
    + Including the DSDT header: 0x44E40019 0x44534454 0x40E40000 .
22. Save as C:\bios_DSDT_workspace\dsdt_section_fix.dump .
23. In UEFITool, Right Click the section and Replace as is... dsdt_section_fix.dump .
    + UEFITool will now replace the table section and adjust a few checksums and location shifts that follow the size\length reduction .
24. File -> Safe Image as... C:\bios_DSDT_workspace\EMBEDDED_OEM_BIOS_DUMP_fix.bin .

### Done!

You can now flash EMBEDDED_OEM_BIOS_DUMP_fix.bin to your bios .  If anything goes wrong. Your stick will brick and won't boot at all .  So, you'd better make a backup on a separate machine of both the original and the new bios and have an SPI programmer to do it .