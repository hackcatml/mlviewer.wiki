# Table of Contents
- [Installation](#installation)
- [Attach](#attach)
- [Move to the Offset](#move-to-the-offset)
- [Move to the Address](#move-to-the-address)
- [Hex Edit](#hex-edit)
- [Watch Memory](#watch-memory)
  - [Refresh memory](#refresh-memory)
  - [Move forward, backward](#move-forward-backward)
- [Read Memory](#read-memory)
- [Disassemble](#disassemble)
- [History](#history)
- [Watch Function](#watch-function)
  - [Backtrace](#backtrace)
  - [Argument menu](#argument-menu)
    - [OnLeave](#onleave)
    - [Hexdump](#hexdump)
    - [Other Read Options](#other-read-options)
    - [Reset](#reset)
- [Watch Registers](#watch-registers)
- [Watchpoint](#watchpoint)
- [Memory Scan](#memory-scan)
- [Memory Patch](#memory-patch)
- [Module Dump](#module-dump)
  - [Il2cpp Dump](#il2cpp-dump)
- [Binary Diff](#binary-diff)

# Installation
Download the release and unzip it, or use:

```
git clone https://github.com/hackcatml/mlviewer
cd mlviewer
```

Run:
```
./mlviewer_macos.sh (for macOS)
.\mlviewer_wincon.bat (for Windows)
```

# Attach
Run the `frida-server` on your device first.

- **Normal attach:**  
  Launch the app and click the `Attach` button.

- **Remote attach:**  
  If running `frida-server` in listening mode with a different port, check the `Remote` checkbox and click the `Attach` button.  
  Enter the IP address and port, then click "OK."

- **Spawn the app and attach:**  
  Check the `Spawn` checkbox and click the `Attach` button.  
  Click the `List` button to display the app's package names.  
  Enter the package name and click the `Spawn` button.  

  If `frida-server` is running in remote mode, check both `Remote` and `Spawn` checkboxes, then click `Attach`.  
  Enter the IP address and port, then click the `List` button to display the package names.

- **PID attach:**  
  Check the `ListPid` checkbox and click `Attach`.  
  Click the `List` button to view the PID list.  
  Enter the name of the app you want to attach to, then click `Attach`.

- **Gadget attach:**  
  This is for Android only.  
  Click the `Gadget` button and read the instructions.  
  Starting from version 2.0.0, `frida-portal` is enabled by default.

# Move to the Offset
Enter the offset you want to move to from the module base and press Enter or click the "GO" button.  
Hexadecimal calculations (e.g., `69a4450 + 100`) are supported.  
This will display the memory at the offset of the specified module in the `Name` input.  
You can change the module by entering a new name in the `Name` input and pressing Enter.  
![image](https://github.com/user-attachments/assets/35c73b67-03cb-496d-b51b-57d10c797456)

# Move to the Address
Enter the address you want to move to and press Enter or click the "GO" button.  
Hexadecimal calculations (e.g., `756966f550 + 100`) are supported.  
This will display the memory at the specified address.  

# Hex Edit
Click the HexEdit button or press `F2` to begin editing the memory.<br>
Edited memory values will be highlighted in red.<br>
When finished, click the Done button or press `F2` again.<br>
![image](https://github.com/user-attachments/assets/5f836eff-11bc-42c9-9622-643d5eb401d9)

# Watch Memory
Check the `Watch` checkbox to enable memory refresh.<br>
You can adjust the refresh interval by increasing or decreasing the number in the field next to the `Watch` checkbox.<br>
![image](https://github.com/user-attachments/assets/027a01df-e0d3-42ff-9e3a-0c406f39fc52)

## Refresh Memory
Click the `↻` button or press `F3` to refresh the memory at the current address.<br>
![image](https://github.com/user-attachments/assets/0f8bd711-a536-4d6f-ba2d-be5d79684c5e)

## Move Forward, Backward
Click the `◀︎` or `▶︎` button to navigate through previously visited addresses.<br>
![image](https://github.com/user-attachments/assets/9044b2f8-4b0c-4aed-842c-277f5ed253d7)

# Read Memory
In the hex code viewer, right-click on a 0, 4, 8, or c position, then select the Read option.  
![image](https://github.com/user-attachments/assets/e58b153b-712e-4d47-905d-1493be9e7335)

The values for uint8, uint16, uint32, uint64, int, float, double, and pointer will be displayed.  
![image](https://github.com/user-attachments/assets/2655c2f1-1019-4b8d-9074-dfb765b9ef78)

# Disassemble
Click the `Disasm` button to display the disassembled code for the current address.<br>
![image](https://github.com/user-attachments/assets/c305726e-cc21-4ad6-b55d-6e11bfc6be2e)

# History
Click the `History` button to view the addresses you've visited.<br>
You can add comments in the Description column.<br>
If functions or registers are being watched by the interceptor, they will be marked as `Watch func` or `Watch regs` in the `Stat` column.<br>
Clicking an address in the history will navigate to that address.<br>
![image](https://github.com/user-attachments/assets/828a0bff-fa10-49e0-b3c1-db1d0570065d)

To manually add an address, click Add to history on the desired address.<br>
![image](https://github.com/user-attachments/assets/838b60cb-805a-40fc-9882-c2358c51d06b)

To remove an address, select it and press the Delete key.  
If the `Stat` of that address is `Watch func` or `Watch regs`, it will also be detached.

# Watch Function
Navigate to the function address first.  
Right-click on the address to display the menu.  
Select `Set Watch Func` to attach Frida's interceptor to that address.  
![image](https://github.com/user-attachments/assets/37a1c3d0-7df8-425d-9f7c-d7e626894d30)

When the function is called, it will appear in the `Watch on Addr` widget.  
`[+]` indicates entering the function, while `[-]` indicates leaving it.  
To adjust the number of arguments to monitor, move the slide bar.  
To clear the widget, click the Clear button.  
Closing the `Watch on Addr` widget will detach all interceptors.  
![image](https://github.com/user-attachments/assets/5c4a966d-4750-4735-b86f-3c9177200364)

## Backtrace
Click the address, then right-click to display the menu.  
Select the `Backtrace` option.  
![image](https://github.com/user-attachments/assets/62867d83-b3e8-4c5d-b143-b385f2c29381)

The backtrace information for that function will be displayed in the `Backtrace` widget.  
Closing the Backtrace widget will cancel the backtrace for that function.  
![image](https://github.com/user-attachments/assets/9e8cc22a-53d8-4067-9513-a68158bc388d)

## Argument Menu
To display the argument menu, click on the argument in the `Watch on Addr` widget, then right-click.  
![image](https://github.com/user-attachments/assets/c597581d-1cbc-4b8c-8841-9832277825e5)

### OnLeave
By checking the OnLeave checkbox, you can view the value of the argument when the function exits. 
![image](https://github.com/user-attachments/assets/86170d11-0b50-49dc-97f1-6cbdf5ef870c)  
![image](https://github.com/user-attachments/assets/e787ba94-2598-49e4-b110-ec79262c34ca)

### Hexdump
If the argument is a pointer and you want a hexdump of that address, select the `hexdump` option from the menu.  
The hexdump result will be displayed in the Hexdump widget.  
![image](https://github.com/user-attachments/assets/1b67ceeb-6aad-4e67-ad07-e18f5e84e71f)

You can adjust the hexdump address by entering an offset from the argument's value or by specifying the address directly.  
For example, if you enter `310` in the Offset field, the hexdump result for `argument's value + 310` will be displayed each time the function is called.  
![image](https://github.com/user-attachments/assets/56c73452-9aa8-450e-bac3-b8391fee14f5)

Additionally, you can read values from the hexdump result by selecting the `Read` option.  
The values for uint8, uint16, uint32, uint64, int, float, double, and pointer will be displayed.  
![image](https://github.com/user-attachments/assets/ed5d6279-e1a0-4f87-83b1-c5cfa8bec539)
![image](https://github.com/user-attachments/assets/778ec980-5851-40ad-983e-5235c9cf1296)

### Other Read Options
The argument menu includes various read options, which interpret the argument as `ptr(<argument>).readOption()` format.  
For example, selecting `readUtf8String` for `args0` will execute `ptr(args0).readUtf8String();`.  

### Reset
Selecting the `Reset` menu will cancel any read options you've chosen, displaying the original argument value before any read option was applied.

# Watch Registers
Navigate to the address first.  
Right-click on the address to display the menu.  
Select `Set Watch Regs` to attach Frida's interceptor to that address.  
![image](https://github.com/user-attachments/assets/9a5542d7-e983-4221-a0ef-f4c41fef219c)

Register values will be displayed in the `Watch on Addr` widget.  
![image](https://github.com/user-attachments/assets/24413ade-2e66-4b53-83e7-de08f6c95d6e)

# Watchpoint
Ensure you are running frida-server version 16.5.0 or higher.  
Navigate to the address, right-click, and select `Set Watchpoint`.  
Currently, only one watchpoint can be set at a time.  
![image](https://github.com/user-attachments/assets/2f124fe8-eb75-4ef1-96eb-62fa4f673068)

Choose the `size` and `type`, then click `Set`.  
If the address is accessed by others, the disassembled code will be displayed.  
Clicking on the disassembled code will navigate to that address.  
![image](https://github.com/user-attachments/assets/2842d681-e5dc-49d9-9b0f-4cdb691da3a7)

# Memory Scan
In the `Scan` tab, first select a value type and enter a value to scan.  
If you check the Hex checkbox, the value will be displayed in little-endian hex format.  
![image](https://github.com/user-attachments/assets/152fbe04-69ea-415b-b7b2-164b0d1d46aa)
![image](https://github.com/user-attachments/assets/ad6f4b6d-e2d4-4d18-b897-80af11863538)

Click `First Scan` in the Scan Result widget. The found results will be displayed.  
![image](https://github.com/user-attachments/assets/97a813e2-14ca-4016-a6bf-cc71d92949b5)

Change the value and click `Next Scan`. This will scan the previously found addresses for the new value you entered.  
If the value has changed at a found address, it will be displayed as `* value`.  
![image](https://github.com/user-attachments/assets/3f0d809e-1b78-43e7-b901-e29409a61033)

Clicking `Stop Scan` while a scan is in progress will stop the scanning.  
Clicking `New Scan` will clear the table, allowing you to start a new scan from `First Scan`.  

If you enter a regex pattern in Exclude Path, scan ranges that include matching paths will be excluded.  
For example, the regex pattern `\/system\/|\/dev\/` will exclude any memory ranges with paths containing `/system/` or `/dev/`.  
The regex pattern `\w+` will exclude any memory ranges with paths containing one or more word characters.  
![image](https://github.com/user-attachments/assets/de7d32f5-a37a-4369-895e-9791d25b7054)

# Memory Patch
In the `Scan Result` widget, right-click on the address and select the `Patch` option,  
![image](https://github.com/user-attachments/assets/2d3695e5-3e08-4450-8e1d-6f87e8a1b579)

or, in the hex viewer, right-click on the address and select the `Memory Patch` option.  
![image](https://github.com/user-attachments/assets/d5c720dc-7db7-4a8e-a09f-ca403828d286)

Select a type of value to write, enter the value, and click the Apply button. This will patch the memory with the specified value.  
![image](https://github.com/user-attachments/assets/36dbc8a0-a227-408a-85fe-01f0812b5d07)

# Module Dump
Go to the `List IMG` tab to display loaded modules.  
![image](https://github.com/user-attachments/assets/7cb9df1a-ec7a-4dea-9505-cc30039e6c9a)

Select the module you want to dump, then click the `Dump` button.  
![image](https://github.com/user-attachments/assets/e0d2b48c-aeaf-492f-a99a-4b924983277f)

The dumped result will appear in red text, and the dumped file will be located in the `dump` directory.  
Note: Android .so file needs to be fixed using [SoFixer](https://github.com/F8LEFT/SoFixer).  
![image](https://github.com/user-attachments/assets/abf0b80e-3d53-4417-a64f-ff2aa8153647)

## Il2cpp Dump
If the application is a unity game, check the `Unity` checkbox and click the `Dump` button.  
The Il2cpp dump will be processed using [frida-il2cpp-bridge](https://github.com/vfsfitvnm/frida-il2cpp-bridge).  
The dumped .cs file will be located in the `dump` directory.  
![image](https://github.com/user-attachments/assets/a8221862-9693-433f-8125-758702fd36b1)

Drag and drop the dumped .cs file into the `Parse Unity Dump File` dialog, then press the `Parse` button.  
The parsed Unity data table will be displayed.  
![image](https://github.com/user-attachments/assets/15786cf4-9e2f-41f1-899f-952c7a2c6587)
![image](https://github.com/user-attachments/assets/e6032422-4b3d-44cf-9ef9-5b87f0570f79)

If you click the method name on the table, then it will navigate to that address.   
![image](https://github.com/user-attachments/assets/e6829157-2020-4f9d-82b0-9d29a79eb779)

# Binary Diff
If you are a modded app analyst, this feature can be quite useful.  
You can compare two dumped binaries: one from the original app and the other from the modded app. (If it's a .so file, you need to fix it using [SoFixer](https://github.com/F8LEFT/SoFixer/releases/tag/v2.1.7).)

Click "Diff" and provide the two files.
Select sections to compare or check "All" (this will compare the entire dumped file, from start to end).
![image](https://github.com/user-attachments/assets/d4a8713f-b3a2-40f3-b764-60f7892f9190)

The differences between the two files will be displayed.
If you want to stop the comparison process, click the "Stop" button.
![image](https://github.com/user-attachments/assets/5aa564df-d2cd-4f08-8f64-f46098ffa117)

