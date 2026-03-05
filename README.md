# CELT codec fix for Team Fortress 2 on Linux

While playing on some community servers, you may encounter a problem where voice chat does not work at all, even though it works fine on other servers. The speech bubble does not appear, you cannot hear other players, and you do not see any voice chat indicators in the HUD, so you cannot tell whether anyone is actually using voice chat. If you open the console, you may see the error message: `Unable to load voice codec 'vaudio_celt'. Voice disabled. (module 0, iface 0, codec 0)`. This indicates that the server is using the old CELT codec for voice chat, which is not available on your system. This is not an issue on other servers because most servers nowadays use the new Steam codec, which works fine on all platforms.

For some reason, Valve has not compiled the CELT codec library for the 64-bit Linux version of TF2 (It is only compiled for the Windows version). This has been an issue for [at least two years](https://github.com/ValveSoftware/Source-1-Games/issues/5520), so it is unlikely that Valve will ever fix it. Fortunately, some people have found a workaround: obtaining the library from an old build of the CS:GO Dedicated Server and patching it to work with other games.

Note: this guide also works for TF2 mods like Team Fortress 2 Classified.

Note: unfortunately, the `vaudio_celt_high` codec is still broken. This patch only fixes the `vaudio_celt` codec.

---

### What the patch does

The original patched file, [posted here](https://www.reddit.com/r/linux_gaming/comments/1pebfic/counter_strike_source_linux_broken_voice_chat_fix), works, but the author did not explain how it actually functions, and running random executable files downloaded off the Internet is not a good idea anyway.

The CS:GO Dedicated Server CELT codec library has to be patched because it depends on another library, libtier0, to work. TF2 includes this library, but under a different name - the CS:GO version is named `libtier0_client.so` while the TF2 version is named `libtier0.so` - so the codec library has to be modified to look for the correct file.

This patch also fixes an error caused by two undefined variables (`LOG_GENERAL` and `CommandLine`). These variables are likely only used in CS:GO, so when the library is used in TF2 they are never initialized, which triggers an error and prevents the codec library from loading.

---

### Patching steps

run Steam with `steam -console` in a terminal

open the `CONSOLE` tab in Steam

run `sDepotDownloadFileFilter "*.so"` and `download_depot 740 740 6998097922547485721` (this downloads the official CS:GO Dedicated Server libraries for Linux) ([explanation for the numbers](https://steamdb.info/depot/740))

go to `~/.steam/steam/ubuntu12_32/steamapps/content/app_740/depot_740/bin/linux64` and copy `vaudio_celt_client.so` to your TF2 directory (`~/.steam/steam/steamapps/common/Team Fortress 2/bin/linux64`)

rename `vaudio_celt_client.so` to `vaudio_celt.so`

in a terminal, go to the `~/.steam/steam/steamapps/common/Team Fortress 2/bin/linux64` directory and run:

```
printf "\x70\x72\x69\x6E\x74\x66\x00\x00\x00\x00\x00" | dd of=vaudio_celt.so bs=1 seek=$((0x0F17)) conv=notrunc
printf "\x70\x72\x69\x6E\x74\x66\x00\x00\x00\x00\x00" | dd of=vaudio_celt.so bs=1 seek=$((0x116F)) conv=notrunc
printf "\x70\x72\x69\x6E\x74\x66\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00" | dd of=vaudio_celt.so bs=1 seek=$((0x117B)) conv=notrunc
printf "\x70\x72\x69\x6E\x74\x66\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00" | dd of=vaudio_celt.so bs=1 seek=$((0x119A)) conv=notrunc
printf "\x2E\x73\x6F\x00\x00\x00\x00\x00\x00\x00" | dd of=vaudio_celt.so bs=1 seek=$((0x1393)) conv=notrunc
```

the CELT codec should work now

---

### Extra tips

#### Fix for missing Chinese/Japanese/Korean characters

For some reason, Valve no longer includes the Chinese/Japanese/Korean font NotoSansCJK-Regular on Linux, which causes some characters to appear as missing. To fix this:

download the font [here](https://github.com/notofonts/noto-cjk/blob/main/Sans/OTC/NotoSansCJK-Regular.ttc), rename it to all lowercase (`notosanscjk-regular.ttc`) and copy it to `~/.steam/steam/steamapps/common/Team Fortress 2/platform/resource/linux_fonts`
