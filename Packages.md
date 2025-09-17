This page documents the available VM packages sorted by category.
The packages in the [FLARE-VM default configuration](https://raw.githubusercontent.com/mandiant/flare-vm/main/config.xml) are marked in bold.
Note that packages installed as dependencies may not be marked in bold and still installed as part of the default configuration.

> **Note:**
> This page is [generated automatically](https://github.com/mandiant/VM-Packages/blob/main/.github/workflows/generate_package_wiki.yml).
> Do not edit it manually.

## Command and Control

| Package | Description |
| ------- | ----------- |
| [c3.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/c3.vm) | C3 (Custom Command and Control) enables rapid prototyping of custom C2 channels, integrating with existing offensive toolkits. [Link](https://github.com/WithSecureLabs/C3) |
| [covenant.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/covenant.vm) | Covenant is a collaborative .NET C2 framework for red teamers. [Link](https://github.com/cobbr/Covenant) |
| [merlin.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/merlin.vm) | Merlin is a cross-platform post-exploitation Command and Control server and agent written in Go. |
| [metasploit.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/metasploit.vm) | Metasploit is a penetration testing framework for finding vulnerabilities, penetration testing, and developing IDS signatures. [Link](https://docs.metasploit.com) |
| [sliver.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sliver.vm) | Sliver is an open source cross-platform adversary emulation/red team framework. |
| [wmimplant.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/wmimplant.vm) | WMImplant is a PowerShell tool using WMI for remote actions and as a C2 channel. [Link](https://github.com/RedSiege/WMImplant) |


## Credential Access

| Package | Description |
| ------- | ----------- |
| [adconnectdump.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/adconnectdump.vm) | This toolkit offers several ways to extract and decrypt stored Azure AD and Active Directory credentials from Azure AD Connect servers. |
| [asreproast.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/asreproast.vm) | Project that retrieves crackable hashes from KRB5 AS-REP responses for users without kerberoast preauthentication enabled. |
| [credninja.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/credninja.vm) | This tool will tell you if the credentials you dumped are valid on the domain, and if you have local administrator access to a host. |
| [dumpert.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/dumpert.vm) | Dumpert is a LSASS memory dumper using direct system calls and API unhooking. [Link](https://github.com/outflanknl/Dumpert) |
| [getlapspasswords.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/getlapspasswords.vm) | PowerShell function to pull the local admin passwords from LDAP, stored there by LAPS. |
| [hashcat.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/hashcat.vm) | Hashcat is a fast password recovery utility. |
| [internal-monologue.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/internal-monologue.vm) | Internal Monologue Attack: Retrieving NTLM Hashes without Touching LSASS |
| [inveigh.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/inveigh.vm) | Inveigh is a cross-platform .NET IPv4/IPv6 machine-in-the-middle tool for penetration testers. |
| [keethief.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/keethief.vm) | Allows for the extraction of KeePass 2.X key material from memory, as well as the backdooring and enumeration of the KeePass trigger system. |
| [kerbrute.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/kerbrute.vm) | A tool to quickly bruteforce and enumerate valid Active Directory accounts through Kerberos Pre-Authentication |
| [mailsniper.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/mailsniper.vm) | MailSniper is a penetration testing tool for searching through email in a Microsoft Exchange environment for specific terms and performing password spraying. |
| [mimikatz.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/mimikatz.vm) | Mimikatz is an open-source application that allows users to view and save authentication credentials such as Kerberos tickets |
| [nanodump.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/nanodump.vm) | A Beacon Object File that creates a minidump of the LSASS process. |
| [rubeus.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/rubeus.vm) | Rubeus is a C# toolset for raw Kerberos interaction and abuses. |
| [safetykatz.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/safetykatz.vm) | SafetyKatz is a combination of slightly modified version of @gentilkiwi's Mimikatz project and @subtee's .NET PE Loader. |
| [sharpcliphistory.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sharpcliphistory.vm) | SharpClipHistory is a .NET 4.5 application written in C# that can be used to read the contents of a user's clipboard history in Windows 10 starting from the 1809 Build. |
| [sharpdump.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sharpdump.vm) | SharpDump is a C# port of PowerSploit's Out-Minidump.ps1 functionality. |
| [sharplaps.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sharplaps.vm) | This executable is made to be executed within Cobalt Strike session using execute-assembly. It will retrieve the LAPS password from the Active Directory. |
| [sharpsecdump.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sharpsecdump.vm) | .Net port of the remote SAM + LSA Secrets dumping functionality of impacket's secretsdump.py |


## Debuggers

| Package | Description |
| ------- | ----------- |
| [capesolo.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/capesolo.vm) | Capesolo is an standalone sandbox tool with unpacker and debugger. [Link](https://github.com/CAPESandbox/CAPEsolo) |
| [ollydbg.plugin.ollydumpex.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ollydbg.plugin.ollydumpex.vm) | Ollydumpex plugin is process memory dumper for OllyDbg and Immunity Debugger. [Link](https://low-priority.appspot.com/ollydumpex/) |
| [ollydbg.plugin.scyllahide.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ollydbg.plugin.scyllahide.vm) | ScyllaHide is an advanced open-source x64/x86 user mode Anti-Anti-Debug library. [Link](https://github.com/x64dbg/ScyllaHide) |
| [ollydbg.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ollydbg.vm) | OllyDbg is a 32-bit assembler level analysing debugger for Windows. Emphasis on binary code analysis makes it particularly useful in cases where source is unavailable. [Link](https://www.ollydbg.de) |
| [ollydbg2.plugin.ollydumpex.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ollydbg2.plugin.ollydumpex.vm) | Ollydumpex plugin is process memory dumper for OllyDbg2 and Immunity Debugger. [Link](https://low-priority.appspot.com/ollydumpex/) |
| [ollydbg2.plugin.scyllahide.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ollydbg2.plugin.scyllahide.vm) | ScyllaHide is an advanced open-source x64/x86 user mode Anti-Anti-Debug library. [Link](https://github.com/x64dbg/ScyllaHide) |
| [ollydbg2.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ollydbg2.vm) | OllyDbg2 is a 32-bit assembler level analysing debugger for Windows. Emphasis on binary code analysis makes it particularly useful in cases where source is unavailable. [Link](http://www.ollydbg.de/) |
| [**ttd.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ttd.vm) | TTD is a time travel debugging command line utility. [Link](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/time-travel-debugging-overview) |
| [**windbg.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/windbg.vm) | WinDbg is a debugger that can be used to analyze crash dumps, debug live user-mode and kernel-mode code, and examine CPU registers and memory. [Link](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/) |
| [**x64dbg.plugin.dbgchild.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/x64dbg.plugin.dbgchild.vm) | DbgChild is an x64dbg plugin to automatically attach to spawned child processes. [Link](https://github.com/therealdreg/DbgChild) |
| [**x64dbg.plugin.ollydumpex.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/x64dbg.plugin.ollydumpex.vm) | Ollydumpex is process memory dumper for OllyDbg and Immunity Debugger. [Link](https://low-priority.appspot.com/ollydumpex/) |
| [**x64dbg.plugin.scyllahide.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/x64dbg.plugin.scyllahide.vm) | ScyllaHide is an advanced open-source x64/x86 user mode Anti-Anti-Debug library. [Link](https://github.com/x64dbg/ScyllaHide) |
| [**x64dbg.plugin.x64dbgpy.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/x64dbg.plugin.x64dbgpy.vm) | X64dbgpy is a a plugin to access the API of x64dbg using Python. [Link](https://github.com/x64dbg/x64dbgpy) |
| [**x64dbg.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/x64dbg.vm) | An open-source user mode debugger for Windows. Optimized for reverse engineering and malware analysis. [Link](https://github.com/x64dbg/x64dbg) |


## Delphi

| Package | Description |
| ------- | ----------- |
| [**idr.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/idr.vm) | IDR (Interactive Delphi Reconstructor) is a decompiler for Delphi-written Windows32 EXEs and DLLs. [Link](https://github.com/crypto2011/IDR) |


## Disassemblers

| Package | Description |
| ------- | ----------- |
| [**binaryninja.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/binaryninja.vm) | Binary Ninja is an interactive decompiler, disassembler, debugger, and binary analysis platform. [Link](https://binary.ninja) |
| [**cutter.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/cutter.vm) | Cutter is a FOSS dissassembler/decompiler. [Link](https://github.com/rizinorg/cutter) |
| [**ghidra.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ghidra.vm) | Ghidra is a software reverse engineering (SRE) suite of tools developed by NSA's Research Directorate in support of the Cybersecurity mission. [Link](https://www.nsa.gov/ghidra) |
| [**idafree.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/idafree.vm) | IDA Free is the free version of IDA Pro, a powerful Interactive DisAssembler and debugger. [Link](https://hex-rays.com/ida-free) |
| [idapro.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/idapro.vm) | IDA Pro 9 is an interactive DisAssembler and debugger. Requires `ida-pro_9*.exe` (optional `.hexlic`) from https://hex-rays.com/ida-pro in the Desktop. [Link](https://hex-rays.com/ida-pro) |


## Documents

| Package | Description |
| ------- | ----------- |
| [**didier-stevens-beta.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/didier-stevens-beta.vm) | DidierStevensSuiteBeta is a collection of beta malware analysis tools by Didier Stevens. [Link](https://github.com/DidierStevens/Beta) |
| [**didier-stevens-suite.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/didier-stevens-suite.vm) | DidierStevensSuite is a collection of malware analysis tools by Didier Stevens. [Link](https://github.com/DidierStevens/DidierStevensSuite) |
| [**ezviewer.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ezviewer.vm) | Ezviewer is a standalone, zero dependency document viewer and hex editor. [Link](https://ericzimmerman.github.io) |
| [**microsoft-office.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/microsoft-office.vm) | Microsoft Office ProPlus2024Retail. |
| [**offvis.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/offvis.vm) | OffVis is an office visualization tool for understanding and deconstructing targeted attacks in .doc, .xls, and .ppt files. [Link](https://msrc.microsoft.com/blog/2009/07/announcing-offvis-1-0-beta/) |
| [**onenoteanalyzer.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/onenoteanalyzer.vm) | OneNoteAnalyzer is a C# based tool for analyzing malicious OneNote documents. [Link](https://github.com/knight0x07/OneNoteAnalyzer) |
| [**pdfstreamdumper.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/pdfstreamdumper.vm) | PDFStreamDumper is a free, open source tool to analyze malicious PDF documents. [Link](https://github.com/zha0/pdfstreamdumper) |


## Exploitation

| Package | Description |
| ------- | ----------- |
| [certify.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/certify.vm) | Certify is a C# tool to enumerate and abuse misconfigurations in Active Directory Certificate Services (AD CS). |
| [microburst.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/microburst.vm) | MicroBurst includes functions and scripts that support Azure Services discovery, weak configuration auditing, and post exploitation actions such as credential dumping. |
| [petitpotam.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/petitpotam.vm) | PoC tool to coerce Windows hosts to authenticate to other machines via MS-EFSRPC EfsRpcOpenFileRaw or other functions |
| [powermad.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/powermad.vm) | Powermad includes a set of functions for exploiting ms-DS-MachineAccountQuota without attaching an actual system to AD |
| [powersploit.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/powersploit.vm) | PowerSploit is a collection of Microsoft PowerShell modules that can be used to aid penetration testers during all phases of an assessment. |
| [powerupsql.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/powerupsql.vm) | PowerUpSQL helps with SQL Server discovery, weak config audits, privilege escalation, and post-exploitation OS command execution. [Link](https://github.com/NetSPI/PowerUpSQL) |
| [powerzure.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/powerzure.vm) | PowerZure is a PowerShell project created to assess and exploit resources within Microsoft’s cloud platform, Azure. |
| [sharpdpapi.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sharpdpapi.vm) | SharpDPAPI is a C# port of some DPAPI functionality from @gentilkiwi's Mimikatz project. |
| [sharpup.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sharpup.vm) | SharpUp is a C# port of various PowerUp functionality for auditing potential privilege escalation paths. |
| [spoolsample.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/spoolsample.vm) | PoC tool to coerce Windows hosts authenticate to other machines via the MS-RPRN RPC interface. |
| [sqlrecon.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sqlrecon.vm) | MSSQL toolkit for reconnaissance and post-exploitation |
| [teamfiltration.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/teamfiltration.vm) | TeamFiltration is a cross-platform framework for enumerating, spraying, exfiltrating, and backdooring O365 AAD accounts. |
| [whisker.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/whisker.vm) | Whisker is a C# tool for Active Directory account takeover via shadow credential injection through msDS-KeyCredentialLink manipulation. [Link](https://github.com/eladshamir/Whisker) |


## File Information

| Package | Description |
| ------- | ----------- |
| [**bindiff.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/bindiff.vm) | BinDiff is a comparison tool for binary files that finds differences and similarities in disassembled code. [Link](https://github.com/google/bindiff) |
| [**die.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/die.vm) | DIE (Detect It Easy) is a tool for file type identification with signature-based and heuristic analysis. [Link](https://github.com/horsicq/Detect-It-Easy) |
| [**exeinfope.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/exeinfope.vm) | Exeinfo PE displays metadata for a variety of file types and identifies many executable packers. [Link](https://github.com/ExeinfoASL/ASL) |
| [exiftool.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/exiftool.vm) | ExifTool is a tool for reading, writing and manipulating metadata. [Link](https://exiftool.org/) |
| [**file.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/file.vm) | file is a Windows port of the Linux `file` utility for checking header magics. [Link](https://github.com/nscaife/file-windows) |
| [**floss.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/floss.vm) | FLOSS automatically deobfuscates strings in malware using advanced static analysis, enhancing basic static analysis like strings.exe. [Link](https://github.com/mandiant/flare-floss) |
| [hasher.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/hasher.vm) | Hasher is a tool to calculate hashes. [Link](https://ericzimmerman.github.io) |
| [**hashmyfiles.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/hashmyfiles.vm) | HashMyFiles calculates and exports various file hashes (MD5, SHA256, etc.) to clipboard and multiple file formats. [Link](https://www.nirsoft.net/utils/hash_my_files.html) |
| [**magika.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/magika.vm) | Magika is an AI powered file type detection tool that uses deep learning to provide accurate detection. [Link](https://google.github.io/magika/) |


## Forensic

| Package | Description |
| ------- | ----------- |
| [aleapp.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/aleapp.vm) | Android Logs Events And Protobuf Parser. |
| [amcacheparser.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/amcacheparser.vm) | Amcache.hve parser with lots of extra features. Handles locked files |
| [appcompatcacheparser.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/appcompatcacheparser.vm) | AppCompatCache aka ShimCache parser. Handles locked files |
| [arsenalimagemounter.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/arsenalimagemounter.vm) | Mounts the contents of disk images as complete disks in Windows. |
| [autopsy.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/autopsy.vm) | Autopsy is a graphical interface to The Sleuth Kit and other open source digital forensics tools. |
| [chainsaw.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/chainsaw.vm) | Chainsaw provides a powerful 'first-response' capability to quickly identify threats within Windows forensic artefacts such as Event Logs and the MFT file. |
| [dcode.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/dcode.vm) | Utility for converting data found on desktop and mobile devices into human-readable timestamps. |
| [event-log-explorer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/event-log-explorer.vm) | Software solution for viewing, analyzing and monitoring events recorded in Microsoft Windows event logs. |
| [evtxecmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/evtxecmd.vm) | Event log (evtx) parser with standardized CSV, XML, and json output! Custom maps, locked file support, and more! |
| [ftk-imager.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ftk-imager.vm) | FTK Imager is a data preview and imaging tool used to acquire electronic evidence in a forensically sound manner. [Link](https://www.exterro.com/digital-forensics-software/ftk-imager) |
| [hayabusa.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/hayabusa.vm) | Windows event log fast forensics timeline generator and threat hunting tool |
| [jlecmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/jlecmd.vm) | Jump List parser |
| [jumplist_explorer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/jumplist_explorer.vm) | GUI based Jump List viewer |
| [kernel-ost-viewer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/kernel-ost-viewer.vm) | Facilitates efficient OST file recovery with features such as advanced message search, snapshot management and diverse file format saving. |
| [kernel-outlook-pst-viewer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/kernel-outlook-pst-viewer.vm) | Standalone platform for opening PST files without installing MS Outlook. |
| [lecmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/lecmd.vm) | Parse lnk files |
| [logfileparser.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/logfileparser.vm) | Decode and dump lots of transaction information from the $LogFile on NTFS. |
| [memprocfs.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/memprocfs.vm) | MemProcFS is an easy and convenient way of viewing physical memory as files in a virtual file system. |
| [mft_explorer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/mft_explorer.vm) | Graphical $MFT viewer |
| [mftecmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/mftecmd.vm) | $MFT, $Boot, $J, $SDS, $I30, and $LogFile (coming soon) parser. Handles locked files |
| [pecmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/pecmd.vm) | Prefetch parser |
| [rbcmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/rbcmd.vm) | Recycle Bin artifact (INFO2/$I) parser |
| [recentfilecacheparser.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/recentfilecacheparser.vm) | RecentFileCache parser |
| [recmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/recmd.vm) | Powerful command line Registry tool searching, multi-hive support, plugins, and more |
| [rla.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/rla.vm) | Replay transaction logs and update Registry hives so they are no longer dirty. Useful when tools do not know how to handle transaction logs |
| [sbecmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sbecmd.vm) | ShellBags Explorer, command line edition, for exporting shellbag data |
| [sdb_explorer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sdb_explorer.vm) | Shim database GUI |
| [shellbags_explorer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/shellbags_explorer.vm) | GUI for browsing shellbags data. Handles locked files |
| [sqlecmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sqlecmd.vm) | Find and process SQLite files according to your needs with maps! |
| [srumecmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/srumecmd.vm) | Process SRUDB.dat and (optionally) SOFTWARE hive for network, process, and energy info! |
| [sumecmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sumecmd.vm) | Process Microsoft User Access Logs found under "C:\Windows\System32\LogFiles\SUM" |
| [testdisk.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/testdisk.vm) | A robust data recovery tool, TestDisk, specializes in restoring lost partitions across diverse filesystems and facilitates file undeletion within supported filesystems. |
| [timeline_explorer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/timeline_explorer.vm) | View CSV and Excel files, filter, group, sort, etc. with ease |
| [vscmount.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/vscmount.vm) | Mount all VSCs on a drive letter to a given mount point |
| [wxtcmd.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/wxtcmd.vm) | Windows 10 Timeline database parser |


## Go

| Package | Description |
| ------- | ----------- |
| [**goresym.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/goresym.vm) | GoReSym is a Go symbol recovery tool. [Link](https://github.com/mandiant/GoReSym) |
| [**gostringungarbler.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/gostringungarbler.vm) | GoStringUngarbler deobfuscates strings in Go binaries obfuscated by garble. [Link](https://github.com/mandiant/gostringungarbler) |


## Hex Editors

| Package | Description |
| ------- | ----------- |
| [**010editor.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/010editor.vm) | 010 Editor is a text and hex editor with Binary Templates technology. [Link](https://www.sweetscape.com/010editor/) |
| [**hxd.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/hxd.vm) | HxD is a fast hex editor for inspecting and editing large files, raw disks, and RAM. [Link](https://mh-nexus.de/en/hxd) |
| [imhex.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/imhex.vm) | ImHex is a hex editor with a custom pattern language, data inspector, disassembler, and file diffing capabilities [Link](https://github.com/WerWolv/ImHex) |


## IDA Plugins

| Package | Description |
| ------- | ----------- |
| [**ida.plugin.capa.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.capa.vm) | capa explorer is an IDAPython plugin that integrates capa with IDA Pro. [Link](https://github.com/mandiant/capa) |
| [**ida.plugin.comida.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.comida.vm) | ComIDA is an IDAPython Plugin that help analyzing modules using COM. [Link](https://github.com/airbus-cert/comida) |
| [**ida.plugin.dereferencing.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.dereferencing.vm) | deREferencing is an IDAPython plugin that enhances registers and stack views by adding dereferenced pointers, colors, and other useful information. [Link](https://github.com/danigargu/deREferencing) |
| [**ida.plugin.diaphora.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.diaphora.vm) | Diaphora is an IDAPython plugin that performs advanced program diffing by comparing assembler, pseudo-code, functions, and data structures. [Link](https://github.com/joxeankoret/diaphora) |
| [ida.plugin.flare-emu.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.flare-emu.vm) | A user friendly scriptable emulation framework that supports multiple binary analysis tools. [Link](https://github.com/mandiant/flare-emu) |
| [**ida.plugin.flare.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.flare.vm) | FLARE IDAPython plugins include Shellcode Hashes to find API calls from hashes and ApplyCalleeType to apply function prototypes to indirect calls. [Link](https://github.com/mandiant/flare-ida) |
| [ida.plugin.hashdb.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.hashdb.vm) | HashDB is an IDAPython plugin that connects to an online community library to look up hashes, identifying API names and strings in malware. [Link](https://github.com/OALabs/hashdb) |
| [**ida.plugin.hrtng.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.hrtng.vm) | hrtng is an IDA Pro plugin with features such as decryption, automation, deobfuscation, patching, lib code recognition and pseudocode transformations. [Link](https://github.com/KasperskyLab/hrtng) |
| [**ida.plugin.ifl.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.ifl.vm) | IFL (Interactive Functions List) is an IDAPython plugin for navigating function references and importing reports from tools like PE-sieve. [Link](https://github.com/hasherezade/ida_ifl) |
| [ida.plugin.lighthouse.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.lighthouse.vm) | Lighthouse is an IDAPython plugin that explores code coverage, providing interactive controls to study execution maps. [Link](https://github.com/gaasedelen/lighthouse) |
| [ida.plugin.sigmaker.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.sigmaker.vm) | Signature Maker is an IDA 9+ Pro plugin that generates signatures. [Link](https://github.com/A200K/IDA-Pro-SigMaker) |
| [**ida.plugin.xray.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.xray.vm) | xray is an IDAPython plugin that filters and colorizes Hexrays decompiler output based on regular expressions to highlight interesting code patterns. [Link](https://github.com/patois/xray) |
| [**ida.plugin.xrefer.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ida.plugin.xrefer.vm) | XRefer is an IDAPython plugin that provides a custom navigation interface with path graphs and Gemini-powered descriptions to speed up analysis. [Link](https://github.com/mandiant/xrefer) |


## InnoSetup

| Package | Description |
| ------- | ----------- |
| [**ifpstools.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ifpstools.vm) | IFPSTools.NET creates, modifies, assembles, and disassembles RemObjects compiled bytecode files. [Link](https://github.com/Wack0/IFPSTools.NET) |
| [**innoextract.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/innoextract.vm) | innoextract unpacks Inno Setup installers and variants. [Link](https://constexpr.org/innoextract) |
| [**innounp.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/innounp.vm) | innounp unpacks Inno Setup installers. [Link](https://github.com/WhatTheBlock/innounp) |
| [**isd.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/isd.vm) | Inno Setup Decompiler provides a useful UI to analyze Inno Setup compiled code scripts. |


## Java and Android

| Package | Description |
| ------- | ----------- |
| [**apktool.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/apktool.vm) | A tool for reverse engineering 3rd party, closed, binary Android apps. |
| [**bytecodeviewer.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/bytecodeviewer.vm) | A lightweight user-friendly Java/Android Bytecode Viewer, Decompiler and more. |
| [**dex2jar.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/dex2jar.vm) | Tools to work with android .dex and java .class files. |
| [openjdk.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/openjdk.vm) | Metapackage for OpenJDK to ensure all packages use the same OpenJDK version. |
| [**recaf.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/recaf.vm) | java bytecode editor |


## Javascript

| Package | Description |
| ------- | ----------- |
| [**js-beautify.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/js-beautify.vm) | JavaScript beautifier and deobfuscator. |
| [**js-deobfuscator.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/js-deobfuscator.vm) | Deobfuscator to remove common JS obfuscation techniques. |
| [**malware-jail.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/malware-jail.vm) | Sandbox for semi-automatic Javascript malware analysis, deobfuscation and payload extraction. |
| [nodejs.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/nodejs.vm) | Metapackage for Node.js to ensure all packages use the same Node.js version. |
| [**obfuscator-io-deobfuscator.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/obfuscator-io-deobfuscator.vm) | A deobfuscator for scripts obfuscated by Obfuscator.io |


## Lateral Movement

| Package | Description |
| ------- | ----------- |
| [invoke-thehash.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/invoke-thehash.vm) | Invoke-TheHash contains PowerShell functions for performing pass the hash WMI and SMB tasks. |
| [sharpexec.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sharpexec.vm) | SharpExec is an offensive security C# tool designed to aid with lateral movement. |


## Memory

| Package | Description |
| ------- | ----------- |
| [**hollowshunter.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/hollowshunter.vm) | Scans all running processes. Recognizes and dumps a variety of potentially malicious implants (replaced/implanted PEs, shellcodes, hooks, in-memory patches). |
| [**pesieve.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/pesieve.vm) | pe-sieve recognizes and dumps variety of implants within the scanned process. |
| [**processdump.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/processdump.vm) | Process Dump is a Windows reverse-engineering command-line tool to dump malware memory components back to disk for analysis. |


## Networking

| Package | Description |
| ------- | ----------- |
| [**fakenet-ng.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/fakenet-ng.vm) | FakeNet-NG is a dynamic network analysis tool. |
| [fiddler.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/fiddler.vm) | Intercepts, decrypts, and analyzes HTTPS traffic |
| [**internet_detector.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/internet_detector.vm) | Tool that changes the background and a taskbar icon if it detects internet connectivity |
| [networkminer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/networkminer.vm) | NetworkMiner is a network forensics tool for extracting artifacts (files, images, emails, passwords) from PCAP files and live traffic.  [Link](https://www.netresec.com/?page=NetworkMiner) |
| [**nmap.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/nmap.vm) | Port scanning utility and nc replacement with extended features |
| [npcap.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/npcap.vm) | Npcap is an architecture for packet capture and network analysis for Windows operating systems, consisting of a software library and a network driver. |
| [openvpn.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/openvpn.vm) | OpenVPN is a full-featured open source SSL VPN solution that accommodates a wide range of configurations. |
| [powercat.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/powercat.vm) | PowerShell implementation of netcat functionality |
| [putty.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/putty.vm) | PuTTY is a free implementation of SSH and Telnet for Windows and Unix platforms, along with an xterm terminal emulator. |
| [streamdivert.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/streamdivert.vm) | StreamDivert is a tool to man-in-the-middle or relay in and outgoing network connections on a system. [Link](https://github.com/jellever/StreamDivert) |
| [telnet.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/telnet.vm) | A network protocol used to virtually access a computer and to provide a two-way, collaborative and text-based communication channel between two machines |
| [windump.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/windump.vm) | Windows version of tcpdump, the command line network analyzer for UNIX |
| [**wireshark.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/wireshark.vm) | Wireshark lets you capture and interactively browse the traffic running on a computer network. |


## PE

| Package | Description |
| ------- | ----------- |
| [**dependencywalker.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/dependencywalker.vm) | Scans PE files and builds a hierarchical tree diagram of all dependent modules |
| [**dll-to-exe.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/dll-to-exe.vm) | Converts a DLL into a ready-to-use EXE |
| [**explorersuite.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/explorersuite.vm) | A suite of tools including CFF Explorer and a process viewer. |
| [pdbs.pdbresym.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/pdbs.pdbresym.vm) | PDBs downloaded using PDBReSym. Requires substantial disk space. |
| [**pe_unmapper.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/pe_unmapper.vm) | Small tool to convert beteween the PE alignments (raw and virtual) |
| [peanatomist.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/peanatomist.vm) | PE Analysis tool providing detailed information |
| [**pebear.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/pebear.vm) | Delivers fast and flexible "first view" for malware analysts |
| [**peid.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/peid.vm) | PEiD detects most common packers, cryptors and compilers for PE files. |
| [**pestudio.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/pestudio.vm) | The goal of pestudio is to spot artifacts of executable files in order to ease and accelerate Malware Initial Assessment. |
| [setdllcharacteristics.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/setdllcharacteristics.vm) | A CLI tool for manipulating ASLR, DEP, and check signature flags of PE files |


## Packers

| Package | Description |
| ------- | ----------- |
| [**advanced-installer.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/advanced-installer.vm) | Advanced Installer is a Windows installer authoring tool that can be used to analyze MSI files. |
| [**asar.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/asar.vm) | asar decompresses .asar archives |
| [**autoit-ripper.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/autoit-ripper.vm) | Extracts compiled AutoIt scripts from PE executables. |
| [**pkg-unpacker.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/pkg-unpacker.vm) | Unpacker for pkg applications. |
| [**uniextract2.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/uniextract2.vm) | Universal Extractor 2 is an unofficial updated and extended version of the original UniExtract by Jared Breland. |
| [**upx.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/upx.vm) | UPX is a free, secure, portable, extendable, high-performance executable packer for several executable formats. |


## Payload Development

| Package | Description |
| ------- | ----------- |
| [badassmacros.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/badassmacros.vm) | Proof of Concept tool to generate malicious macros leveraging techniques like VBA Purging and Shellcode Obfuscation to evade AV engines. |
| [confuserex.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/confuserex.vm) | ConfuserEx is a open-source protector for .NET applications. It is the successor of Confuser project. |
| [dotnettojscript.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/dotnettojscript.vm) | A tool to generate a JScript which bootstraps an arbitrary .NET Assembly and class. |
| [evilclippy.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/evilclippy.vm) | A cross-platform assistant for creating malicious MS Office documents. Can hide VBA macros, stomp VBA code (via P-Code) and confuse macro analysis tools. |
| [gadgettojscript.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/gadgettojscript.vm) | A tool for generating .NET serialized gadgets that can trigger .NET assembly load/execution when deserialized using BinaryFormatter from JS/VBS/VBA scripts. |
| [invokedosfuscation.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/invokedosfuscation.vm) | Invoke-DOSfuscation is a PowerShell v2.0+ compatible cmd.exe command obfuscation framework. |
| [invokeobfuscation.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/invokeobfuscation.vm) | Invoke-Obfuscation is a PowerShell v2.0+ compatible PowerShell command and script obfuscator. |
| [stracciatella.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/stracciatella.vm) | Powershell runspace from within C# (aka SharpPick technique) with AMSI, ETW and Script Block Logging disabled. |
| [syswhispers2.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/syswhispers2.vm) | SysWhispers helps with evasion by generating header/ASM files implants can use to make direct system calls. |
| [syswhispers3.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/syswhispers3.vm) | SysWhispers helps with evasion by generating header/ASM files implants can use to make direct system calls. |
| [unhook-bof.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/unhook-bof.vm) | This is a Beacon Object File to refresh DLLs and remove their hooks. The code is from Cylance's Universal Unhooking research. |


## Privilege Escalation

| Package | Description |
| ------- | ----------- |
| [juicypotato.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/juicypotato.vm) | Juicy Potato is a local privilege escalation tool for Windows, allowing elevation from a service account to NT AUTHORITY\SYSTEM by abusing COM servers. [Link](https://github.com/ohpe/juicy-potato) |


## Productivity Tools

| Package | Description |
| ------- | ----------- |
| [**7zip.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/7zip.vm) | 7-zip with NSIS script decompiling that adds an `unzip infected` option to the right click menu. [Link](https://github.com/myfreeer/7z-build-nsis) |
| [**chrome.extensions.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/chrome.extensions.vm) | Chrome extensions for popular crypto wallets and password managers to aid in the analysis of credential stealers. |
| [**cmder.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/cmder.vm) | cmder is a console emulator. [Link](https://github.com/cmderdev/cmder) |
| [**cygwin.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/cygwin.vm) | cygwin (Unix-like environment and command-line interface) and useful cygwin packages. [Link](https://www.cygwin.com) |
| [dokan.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/dokan.vm) | Dokan simplifies Windows custom file system creation, similar to Linux's FUSE, without requiring device drivers. [Link](https://github.com/dokan-dev/dokany) |
| [googlechrome.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/googlechrome.vm) | Google Chrome is a web browser with powerful DevTools. [Link](https://www.google.com/chrome) |
| [**ipython.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ipython.vm) | IPython is an interactive Python shell. [Link](https://ipython.org) |
| [**nasm.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/nasm.vm) | NASM (Netwide Assembler) is an assembler that supports multiple output formats. [Link](https://github.com/netwide-assembler/nasm) |
| [**notepadplusplus.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/notepadplusplus.vm) | Notepad++ is a powerful source code editor. [Link](https://github.com/notepad-plus-plus/notepad-plus-plus) |
| [**notepadpp.plugin.compare.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/notepadpp.plugin.compare.vm) | ComparePlus is a Notepad++ plugin to compare files. [Link](https://github.com/pnedev/comparePlus) |
| [**notepadpp.plugin.jstool.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/notepadpp.plugin.jstool.vm) | JSTool is a Notepad++ plugin to format JavaScript and JSON. [Link](https://github.com/sunjw/jstoolnpp) |
| [**notepadpp.plugin.xmltools.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/notepadpp.plugin.xmltools.vm) | XMLTools is a Notepad++ plugin for editing XML. [Link](https://github.com/morbac/xmltools) |
| [tor-browser.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/tor-browser.vm) | The Tor software protects you by bouncing your communications around a distributed network of relays run by volunteers all around the world. |
| [**vcbuildtools.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/vcbuildtools.vm) | Metapackage that requires the dependencies visualstudio2017buildtools and visualstudio2017-workload-vctools |
| [vcredist140.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/vcredist140.vm) | Metapackage for Python 3 to ensure all packages use the same Python version. |
| [visualstudio.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/visualstudio.vm) | Visual Studio is an IDE, installed with useful components and workloads. Takes long to install and requires substantial disk space. |
| [**vscode.extension.jupyter.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/vscode.extension.jupyter.vm) | Jupyter notebook support, interactive programming and computing that supports Intellisense, debugging and more. |
| [**vscode.extension.python.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/vscode.extension.python.vm) | Python language support with extension access points for IntelliSense (Pylance), Debugging (Python Debugger), linting, formatting, refactoring, unit tests, and more. |
| [**vscode.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/vscode.vm) | VSCode is a modern, open-source code editor. |
| [**windows-terminal.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/windows-terminal.vm) | Windows Terminal is a new, modern, feature-rich, productive terminal application for command-line users. |


## Python

| Package | Description |
| ------- | ----------- |
| [**libraries.python3.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/libraries.python3.vm) | Python 3 libraries useful for common reverse engineering tasks. |
| [**pycdas.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/pycdas.vm) | pycdas is a Python byte-code disassembler. [Link](https://github.com/zrax/pycdc) |
| [**pycdc.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/pycdc.vm) | pycdc is a Python decompiler. [Link](https://github.com/zrax/pycdc) |
| [python3.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/python3.vm) | Python 3. |
| [**uncompyle6.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/uncompyle6.vm) | uncompyle6 is a decompiler for Python 1.0-3.8. [Link](https://github.com/rocky/python-uncompyle6) |
| [**unpyc3.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/unpyc3.vm) | unpyc3 is a decompiler for Python 3.7+. [Link](https://github.com/greyblue9/unpyc37-3.10) |


## Reconnaissance

| Package | Description |
| ------- | ----------- |
| [azurehound.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/azurehound.vm) | AzureHound is the BloodHound data collector for Microsoft Azure. |
| [bloodhound-custom-queries.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/bloodhound-custom-queries.vm) | Custom Query list for the Bloodhound GUI based off my cheatsheet |
| [bloodhound.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/bloodhound.vm) | BloodHound uses graph theory to reveal the hidden and often unintended relationships within an Active Directory environment. |
| [egress-assess.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/egress-assess.vm) | Egress-Assess is a tool used to test egress data detection capabilities. |
| [gobuster.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/gobuster.vm) | Directory/file and DNS busting tool written in Go |
| [gowitness.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/gowitness.vm) | gowitness uses Chrome Headless for website screenshots and provides a built-in report viewer. [Link](https://github.com/sensepost/gowitness) |
| [group3r.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/group3r.vm) | Group3r is a tool for pentesters and red teamers to rapidly enumerate relevant settings in AD Group Policy, and to identify exploitable misconfigurations. |
| [ldapnomnom.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/ldapnomnom.vm) | Anonymously bruteforce Active Directory usernames from Domain Controllers by abusing LDAP Ping requests (cLDAP) |
| [mfasweep.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/mfasweep.vm) | MFASweep is a PowerShell script that attempts to log in to various Microsoft services using a provided set of credentials and will attempt to identify if MFA is enabled. |
| [netgpppassword.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/netgpppassword.vm) | .NET/C# implementation of Get-GPPPassword. Retrieves the plaintext password and other information for accounts pushed through Group Policy Preferences. |
| [outflank-c2-tool-collection.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/outflank-c2-tool-collection.vm) | Contains a collection of tools which integrate with Cobalt Strike (and possibly other C2 frameworks) through BOF and reflective DLL loading techniques. |
| [routesixtysink.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/routesixtysink.vm) | Route Sixty-Sink identifies .NET assembly vulnerabilities using automated source-to-sink analysis. [Link](https://github.com/mandiant/route-sixty-sink) |
| [seatbelt.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/seatbelt.vm) | Seatbelt is a C# project that performs a number of security oriented host-survey "safety checks" relevant from both offensive and defensive security perspectives. |
| [sharphound.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sharphound.vm) | SharpHound is an Active Directory ingester tool for BloodHound. |
| [sharpview.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sharpview.vm) | .NET port of PowerView used for information gathering within Active Directory |
| [sharpwmi.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sharpwmi.vm) | SharpWMI is a C# implementation of various WMI functionality. |
| [situational-awareness-bof.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/situational-awareness-bof.vm) | Situational Awareness BOF offers basic host checks in a Beacon Object File, enabling pre-execution reconnaissance before more invasive commands. [Link](https://github.com/trustedsec/CS-Situational-Awareness-BOF) |
| [snaffler.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/snaffler.vm) | Snaffler is a tool for enumerating accessible SMB shares in an Active Directory environment. |
| [trustedsec-remote-ops-bof.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/trustedsec-remote-ops-bof.vm) | Addition to Situational Awareness BOFs intended for single task Windows primitives such as creating a task, stopping a service, etc. |


## Registry

| Package | Description |
| ------- | ----------- |
| [**reg_export.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/reg_export.vm) | A CLI that exports the raw content of a registry value to a file |
| [**regcool.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/regcool.vm) | RegCool is a flexible editor for the Windows registry database. [Link](https://kurtzimmermann.com) |
| [registry_explorer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/registry_explorer.vm) | Registry viewer with searching, multi-hive support, plugins, and more. Handles locked files |
| [**regshot.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/regshot.vm) | Regshot is a registry comparison tool for tracking system changes by comparing registry snapshots. [Link](https://sourceforge.net/projects/regshot) |
| [total-registry.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/total-registry.vm) | Replacement for the Windows built-in Regedit.exe tool with improved features. |


## Shellcode

| Package | Description |
| ------- | ----------- |
| [**blobrunner.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/blobrunner.vm) | BlobRunner is a simple tool to quickly debug shellcode extracted during malware analysis. |
| [**blobrunner64.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/blobrunner64.vm) | BlobRunner is a simple tool to quickly debug shellcode extracted during malware analysis. |
| [**scdbg.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/scdbg.vm) | scdbg is an emulation based shellcode API logger and debugger |
| [**sclauncher.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/sclauncher.vm) | A small program to load 32-bit shellcode and allow for execution or debugging. Can also output PE files from shellcode. |
| [**sclauncher64.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/sclauncher64.vm) | A small program to load 64-bit shellcode and allow for execution or debugging. Can also output PE files from shellcode. |
| [**shellcode_launcher.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/shellcode_launcher.vm) | Shellcode launcher utility |


## Utilities

| Package | Description |
| ------- | ----------- |
| [**angr.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/angr.vm) | angr is a multi-architecture binary analysis toolkit providing features like disassembly, IR lifting, program instrumentation, symbolic execution, and decompilation. |
| [**apimonitor.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/apimonitor.vm) | API Monitor lets you monitor and control API calls made by applications and services. |
| [bstrings.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/bstrings.vm) | Find them strings yo. Built in regex patterns. Handles locked files |
| [**capa-explorer-web.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/capa-explorer-web.vm) | Web interface for exploring and understanding capa results |
| [**capa.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/capa.vm) | capa detects capabilities in executable files. You run it against a PE file or shellcode and it tells you what it thinks the program can do. |
| [**cryptotester.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/cryptotester.vm) | Utility tool for performing cryptanalysis with a focus on ransomware cryptography |
| [**cyberchef.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/cyberchef.vm) | The Cyber Swiss Army Knife - a web app for encryption, encoding, compression, data analysis, and more. |
| [**keystone.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/keystone.vm) | Keystone is a Python library providing a multi-platform, multi-architecture assembler. |
| [**map.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/map.vm) | Handful of small utility type applications useful for analyzing malicious code. |
| [**pdbresym.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/pdbresym.vm) | PDBReSym simplifies and optimizes interacting with the Microsoft Symbol Server to download PDBs. [Link](https://github.com/mandiant/STrace) |
| [**pma-labs.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/pma-labs.vm) | Binaries for the book Practical Malware Analysis |
| [**procdot.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/procdot.vm) | Creates visual graphs from procmon output |
| [**rat-king-parser.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/rat-king-parser.vm) | multi-family RAT config parser/extractor |
| [**resourcehacker.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/resourcehacker.vm) | Resource Hacker is a resource editor for 32bit and 64bit Windows applications. |
| [rpcview.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/rpcview.vm) | RpcView is an open-source tool to explore and decompile all RPC functionalities present on a Microsoft system |
| [sqlitebrowser.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/sqlitebrowser.vm) | Open source tool to create, design, and edit database files compatible with SQLite. |
| [**sysinternals.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/sysinternals.vm) | Sysinternals suite. |
| [**systeminformer.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/systeminformer.vm) | A free, powerful, multi-purpose tool that helps you monitor system resources, debug software and detect malware. |
| [vnc-viewer.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/vnc-viewer.vm) | Tool for connecting to and interacting with VNC servers. |
| [winscp.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/winscp.vm) | WinSCP is an open source free SFTP client, SCP client, FTPS client and FTP client for Windows. Its main function is file transfer between a local and a remote computer. |
| [**yara.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/yara.vm) | YARA helps identify and classify malware by creating rules based on textual or binary patterns. |


## Visual Basic

| Package | Description |
| ------- | ----------- |
| [**vb-decompiler-lite.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/vb-decompiler-lite.vm) | VB Decompiler is a decompiler for Visual Basic, VB.NET and C# applications. [Link](https://www.vb-decompiler.org) |
| [**vbdec.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/vbdec.vm) | VBDec is a VB File format viewer, P-Code Disassembler and debugger. [Link](https://sandsprite.com/vbdec) |


## Web Application

| Package | Description |
| ------- | ----------- |
| [burp-free.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/burp-free.vm) | Burp Suite Community Edition is the free version of the platform for web application security testing, used to find and exploit vulnerabilities. [Link](https://portswigger.net/burp/communitydownload) |


## Wordlists

| Package | Description |
| ------- | ----------- |
| [fuzzdb.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/fuzzdb.vm) | FuzzDB is the most comprehensive open dictionary of fault injection patterns, predictable resource locations, and regex for matching server responses. |
| [payloadsallthethings.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/payloadsallthethings.vm) | A list of useful payloads and bypasses for Web Application Security. |
| [seclists.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/seclists.vm) | SecLists is the security tester's companion. It's a collection of multiple types of lists used during security assessments, collected in one place. |
| [statistically-likely-usernames.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/statistically-likely-usernames.vm) | This resource contains wordlists for creating statistically likely usernames for use in username-enumeration, simulated password-attacks and other security testing tasks. |


## dotNet

| Package | Description |
| ------- | ----------- |
| [**codetrack.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/codetrack.vm) | CodeTrack is a free .NET Performance Profile and Execution Analyzer. [Link](https://www.getcodetrack.com) |
| [**de4dot-cex.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/de4dot-cex.vm) | de4dot CEx is a de4dot fork with full support for vanilla ConfuserEx. [Link](https://github.com/ViRb3/de4dot-cex) |
| [**dnlib.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/dnlib.vm) | dnlib is a .NET module/assembly reader/writer library. [Link](https://github.com/0xd4d/dnlib) |
| [**dnspyex.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/dnspyex.vm) | dnSpyEx is a unofficial continuation of the dnSpy project which is a debugger and .NET assembly editor. [Link](https://github.com/dnSpyEx/dnSpy) |
| [**dotdumper.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/dotdumper.vm) | DotDumper is an automatic unpacker and logger for DotNet Framework targeting files. [Link](https://github.com/advanced-threat-research/DotDumper) |
| [dotnet-6.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/dotnet-6.vm) | .NET 6. |
| [dotnet-8.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/dotnet-8.vm) | .NET 8. |
| [dotnet-9.vm](https://github.com/mandiant/VM-Packages/tree/main/packages/dotnet-9.vm) | .NET 9. |
| [**extreme_dumper.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/extreme_dumper.vm) | ExtremeDumper is a .NET Assembly Dumper from memory of processes. [Link](https://gitee.com/keyestore/ExtremeDumper) |
| [**garbageman.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/garbageman.vm) | GarbageMan is a set of tools designed for .NET heap analysis. [Link](https://github.com/WithSecureLabs/GarbageMan) |
| [**ilspy.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/ilspy.vm) | ILSpy is a .NET assembly browser and decompiler. [Link](https://github.com/icsharpcode/ILSpy) |
| [**net-reactor-slayer.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/net-reactor-slayer.vm) | NETReactorSlayer is a deobfuscator and unpacker for Eziriz .NET Reactor. [Link](https://github.com/SychicBoy/NETReactorSlayer) |
| [**psnotify.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/psnotify.vm) | psnotify is a POC tool to fight .NET anti-dumping tricks. [Link](https://github.com/WithSecureLabs/GarbageMan/tree/master/psnotify) |
| [**rundotnetdll.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/rundotnetdll.vm) | RunDotNetDll is a utility to list all methods of a given .NET Assembly and to invoke them. [Link](https://github.com/enkomio/RunDotNetDll) |
| [**sfextract.vm**](https://github.com/mandiant/VM-Packages/tree/main/packages/sfextract.vm) | sfextract extracts contents (assemblies, configuration, etc.) from .NET single file bundles. [Link](https://github.com/Droppers/SingleFileExtractor) |


