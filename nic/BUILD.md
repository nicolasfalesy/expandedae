# expandedae 2.1.4-nic1: how it is built

The jar is the official CurseForge `expandedae-2.1.4.jar` (file 9021958) with ONE class replaced:
`lu/kolja/expandedae/terminal/ExpEncodingTerminalMenu.class`, compiled from this branch. Built on the NAS
on 2026-11-30, so no Gradle or NeoForge download is needed.

1. Compile-only AE2 stub: copy `appeng/menu/me/items/PatternEncodingTermMenu.class` out of the pack's AE2 jar and
   flip the field `encodedPatternSlot` from private to public (this mod's `META-INF/accesstransformer.cfg` does
   the same at runtime). Put it first on the classpath.
2. In `eclipse-temurin:21.0.8_9-jdk` (sha256:7d1d666d...), with the server's `mods/` and `libraries/` mounted:
   `javac -proc:none --release 21 -cp <stub>:<every jar except expandedae>:<official 2.1.4 jar> ExpEncodingTerminalMenu.java`
3. Proof the toolchain is faithful: compiling the UNCHANGED upstream file gives `javap -c -p` output identical to
   the class in the official jar.
4. Copy the official jar entry by entry, swapping only that class. Check that exactly one entry's CRC differs.
