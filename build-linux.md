# Building Sming on Linux

  - Download [ESP Open SDK](https://github.com/pfalcon/esp-open-sdk)
  - Before running make run these commands:

```bash
    # Make sure the following path is pointing to your esp-open-sdk directory:
    export ESP_OPEN_SDK="/home/build/esp-open-sdk"
    #######
    export SDK_BASE="${ESP_OPEN_SDK}/sdk"
    export XTENSA_TOOLS_ROOT="${ESP_OPEN_SDK}/xtensa-lx106-elf/bin"
    export SDK_TOOLS="${SDK_BASE}/tools"
    export ESPTOOL="${ESP_OPEN_SDK}/esptool/esptool.py"
    export COMPILE="gcc"
    export PATH=${ESP_OPEN_SDK}/xtensa-lx106-elf/bin:$PATH
    ln -s ${SDK_TOOLS}/gen_appbin.py ${SDK_TOOLS}/gen_appbin.exe
    chmod +rx ${SDK_TOOLS}/gen_appbin.exe
```

After that Makefiles in Sming examples should build firmware.