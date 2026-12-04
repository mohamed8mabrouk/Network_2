[README .md](https://github.com/user-attachments/files/35855873/README.md)
# Enterprise CCNA Lab

شبكة مؤسسية كاملة على Packet Tracer 8.2.2 بتغطي أغلب مواضيع CCNA: HQ فيه redundancy كاملة، وفرع (Branch)، وISP.

> **تنبيه:** الملف اتعدّل برمجياً ومااتفتحش على Packet Tracer قبل التسليم. لو `Enterprise_Lab_CCNA.pkt` ماتفتحش، استخدم `Enterprise_Lab_CCNA_ConfigOnly.pkt`، ولو الإعدادات ماظهرتش الصق الأوامر من `CCNA_Configs.txt`.

## الملفات

| الملف | الوصف |
|---|---|
| `Enterprise_Lab_CCNA.pkt` | النسخة الكاملة: 13 جهاز و15 رابط |
| `Enterprise_Lab_CCNA_ConfigOnly.pkt` | الأجهزة الأصلية (9 أجهزة) بالإعدادات الجديدة بس |
| `CCNA_Configs.txt` | أوامر CLI لكل جهاز بالترتيب: ISP, R1, R3, R2, SW1, SW3, SW2 |

## الخطوات الأولى (مهم)

1. **SSH:** على كل راوتر وسويتش اكتب `crypto key generate rsa modulus 1024`. المفاتيح مابتتخزنش في الملف، وبدونها الـ VTY مش هيشتغل، بس الـ console شغال.
2. **PCs:** افتح PC1..PC5 → Desktop → IP Configuration → اختار **DHCP**.
3. **استنى حوالي دقيقة** عشان STP وLACP وOSPF وHSRP يستقروا.
4. **الباسورد لكل الأجهزة:** `Cisco@123` (المستخدم `admin`).

## الأجهزة

| الجهاز | الدور | الموديل |
|---|---|---|
| ISP | الإنترنت المحاكي (Loopback 8.8.8.8) | 2911 |
| R1 | راوتر HQ الأساسي (HSRP active لـ VLAN10 وVLAN99) | 2911 |
| R3 | راوتر HQ الاحتياطي (HSRP active لـ VLAN20) | 2911 |
| R2 | راوتر الفرع | 2911 |
| SW1 | Access/Distribution في HQ، وهو STP root | 2960-24TT |
| SW3 | Access في HQ، وهو STP secondary | 2960-24TT |
| SW2 | سويتش الفرع | 2960-24TT |
| PC1, PC4 | VLAN10 (Sales) | PC-PT |
| PC2, PC5 | VLAN20 (IT) | PC-PT |
| PC3 | VLAN30 (Branch) | PC-PT |

## التوصيلات

| من | إلى | الشبكة / الملاحظة |
|---|---|---|
| ISP Gi0/0 | R1 Gi0/0 | 200.1.1.0/30 |
| ISP Gi0/1 | R3 Gi0/0 | 200.2.2.0/29 |
| R1 Gi0/1 | R2 Gi0/1 | 10.0.12.0/30 (OSPF) |
| R3 Gi0/1 | R2 Gi0/2 | 10.0.23.0/30 (OSPF) |
| R1 Gi0/2 | SW1 Gi0/1 | Trunk |
| R3 Gi0/2 | SW1 Gi0/2 | Trunk |
| SW1 Fa0/22 | SW3 Fa0/22 | Trunk إضافي (بيتعمله blocking بالـ STP) |
| SW1 Fa0/23-24 | SW3 Fa0/23-24 | EtherChannel (LACP) Po1 |
| SW1 Fa0/1, Fa0/2 | PC1, PC2 | Access VLAN10 / VLAN20 |
| SW3 Fa0/1, Fa0/2 | PC4, PC5 | Access VLAN10 / VLAN20 |
| R2 Gi0/0 | SW2 Fa0/1 | Access VLAN30 |
| SW2 Fa0/2 | PC3 | Access VLAN30 |

## خطة العناوين

### IPv4

| الشبكة | العنوان | الاستخدام |
|---|---|---|
| VLAN10 Sales | 192.168.10.0/24 | VIP `.1`، R1 `.2`، R3 `.3`، DHCP من R1 |
| VLAN20 IT | 192.168.20.0/24 | VIP `.1`، R1 `.2`، R3 `.3`، DHCP من R1 |
| VLAN99 Mgmt | 192.168.99.0/24 | VIP `.1`، R1 `.2`، R3 `.3`، SW1 `.11`، SW3 `.12` (ثابت) |
| VLAN30 Branch | 192.168.30.0/24 | R2 `.1`، SW2 `.2`، DHCP من R2 |
| R1–R2 | 10.0.12.0/30 | R1 `.1`، R2 `.2` |
| R3–R2 | 10.0.23.0/30 | R2 `.1`، R3 `.2` |
| R1–ISP | 200.1.1.0/30 | ISP `.1`، R1 `.2` |
| R3–ISP | 200.2.2.0/29 | ISP `.1`، R3 `.2`، NAT pool `.3–.6` |

### IPv6

| الشبكة | العنوان |
|---|---|
| ISP–R1 | 2001:DB8:1:1::/64 |
| ISP–R3 | 2001:DB8:1:2::/64 |
| R1–R2 | 2001:DB8:12::/64 |
| R3–R2 | 2001:DB8:23::/64 |
| VLAN10 | 2001:DB8:10:10::/64 |
| VLAN20 | 2001:DB8:10:20::/64 |
| Branch | 2001:DB8:30:30::/64 |
| ISP Loopback | 2001:DB8:8::8/128 |

## VLANs

| VLAN | الاسم | ملاحظات |
|---|---|---|
| 10 | SALES | |
| 20 | IT | |
| 30 | BRANCH | في الفرع بس |
| 99 | MANAGEMENT | Native VLAN على الـ trunks |
| 999 | BLACKHOLE | للبورتات غير المستخدمة (shutdown) |

## مواضيع CCNA المطبقة

**Network Access**
- VLANs وTrunking (802.1Q) وNative VLAN وallowed VLAN list وتعطيل DTP.
- Router-on-a-stick بـ sub-interfaces.
- EtherChannel بـ LACP.
- Rapid-PVST وroot primary/secondary وPortFast وBPDU Guard.

**IP Connectivity**
- OSPFv2 single-area مع MD5 authentication وpoint-to-point وreference bandwidth وpassive-interface default.
- Default route ونشرها بـ OSPF، وR3 بيعلن default بـ metric أعلى عشان R1 يبقى المفضل.
- OSPFv3 وIPv6 static default route.

**IP Services**
- DHCP server وexcluded addresses.
- NAT/PAT: interface overload على R1، وpool overload على R3.
- NTP (R1 هو master) وSNMP وSyslog.
- HSRP مع load balancing بين الـ VLANs.

**Security**
- Named Extended ACL وNamed Standard ACL على الـ VTY.
- Port Security وDHCP Snooping.
- enable secret وservice password-encryption وlocal users وSSH-only وbanner.

## أوامر التحقق

```
! HQ
R1# show standby brief            ! R1 active لـ 10 و99، R3 active لـ 20
SW1# show spanning-tree summary   ! SW1 root للـ VLANs 10,20,99
SW3# show spanning-tree vlan 10   ! Fa0/22 متوقع يكون Blocking/Alternate
SW1# show etherchannel summary    ! Po1 (SU) وFa0/23 وFa0/24 (P)
SW1# show interfaces trunk
SW1# show ip dhcp snooping
SW1# show port-security interface fa0/1

! Routing
R2# show ip ospf neighbor         ! جيران R1 وR3 في حالة FULL
R2# show ip route ospf            ! الـ default من R1 (E2)
R1# show ipv6 route ospf
R1# show ip nat translations
R3# show ip nat translations

! Management
R1# show ntp status
R1# show access-lists
```

## اختبارات الاتصال

| الاختبار | المتوقع |
|---|---|
| PC1 ping `8.8.8.8` | ينجح |
| PC2 ping `8.8.8.8` | ينجح |
| PC3 ping `8.8.8.8` | ينجح (عبر R2 ثم R1) |
| PC1 ping PC3 | ينجح |
| PC2 ping PC1 | **يفشل** (ACL: IT محظور عليه Sales) |
| PC3 ping `192.168.99.11` | **يفشل** (ACL على R2: Branch محظور عليه الـ Management) |
| PC2 SSH إلى `192.168.99.1` | ينجح (بعد توليد مفاتيح RSA) |

### اختبار الـ Failover
1. اعمل `shutdown` لـ R1 Gi0/2 → R3 بيبقى active لكل الـ VLANs والبنج لـ `8.8.8.8` يكمل.
2. اعمل `shutdown` لـ R1 Gi0/0 → الفرع يخرج للإنترنت عبر R3 بعد ما OSPF يتقارب.
3. اعمل `shutdown` لواحد من كابلات Fa0/23 أو Fa0/24 → الـ EtherChannel يفضل شغال.

## مشاكل محتملة

| المشكلة | الحل |
|---|---|
| الـ PC مابياخدش IP | تأكد إنه على DHCP، وإن الـ trunks فيها VLAN 10 و20، وإن `show ip dhcp snooping` بيعتبر الـ trunks trusted |
| SSH مابيشتغل | ولّد مفاتيح RSA، واتأكد إنك بتدخل من شبكة مسموحة في `MGMT_ONLY` (VLAN99 أو VLAN20 أو 10.0.0.0/8) |
| بورت بقى err-disabled | غالباً Port Security أو BPDU Guard: `shutdown` ثم `no shutdown` على البورت |
| EtherChannel مش بيتكوّن | اتأكد إن Fa0/23-24 على السويتشين نفس الـ speed/duplex وكلاهما `mode active` |
| الإعدادات ماظهرتش بعد فتح الملف | الصق الأوامر من `CCNA_Configs.txt` |

## حدود التصميم
- DHCP للـ HQ شغال من R1 بس (single point of failure).
- مفيش DAI وStatic NAT وWireless وServer في الملف.
- أمر `violation restrict` على Port Security اتختار عشان ماتقفلش على نفسك أثناء التجارب.
