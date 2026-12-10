This realtek-only half is not applied on ImmortalWrt/NX54: the base kernel
does not carry net/dsa/tag_rtl8365mb_8021q.c and its rtl8365mb_main.c differs.
It lives in a subdirectory because scripts/patch-kernel.sh ignores subdirectories.
The applied half is ../779-net-dsa-8021q-taggers-a-VID-belongs-to-a-VLAN-aware-bridge-only.patch.
