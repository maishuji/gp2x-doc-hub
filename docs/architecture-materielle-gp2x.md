# Architecture matérielle de la GP2X — diagrammes de référence

> **État de la documentation — 17 décembre 2026**
>
> Cette page s’adresse aux développeurs du futur firmware. Elle traite d’abord la **GP2X F100**, puis indique ce qui change sur la F200, la Wiz et la Caanoo. Elle complète les fiches matérielles par modèle ([F100](composants-gp2x-f100.md), [F200](composants-gp2x-f200.md), [Wiz](composants-gp2x-wiz.md), [Caanoo](composants-caanoo.md)) : ces fiches disent **ce que contient** la console ; cette page montre **comment les composants sont reliés** et sous quelle forme le logiciel les voit.
>
> Aucun diagramme n’a été validé sur une console ouverte ni par une mesure. Ce sont des reconstructions à partir du code source historique et de la documentation communautaire.

## Comment lire cette page

Les adresses, numéros de GPIO et IRQ proviennent surtout du **noyau Open2X Linux 2.4.26**. Le code a été lu dans le SVN Open2X à la **révision r376**, en lecture seule, le 17 décembre 2026, avec la configuration [`.config.f100`](https://sourceforge.net/p/open2x/code/HEAD/tree/trunk/kernel/linux-open2x-2.4.26_FW2-3/.config.f100). Ce code décrit ce que le **noyau historique** programme. Il ne prouve pas le câblage réel de chaque révision de carte F100.

| Étiquette | Signification |
|---|---|
| **[SOURCE]** | Valeur lue directement dans le code r376 ou la configuration F100 ; fichier cité en fin de page |
| **[DOC]** | Documentation communautaire ou fiche constructeur, sans vérification par nous |
| **[DÉDUIT]** | Interprétation cohérente des sources, non démontrée |
| **[À VÉRIFIER]** | Hypothèse ou inconnue à lever sur une console réelle |

Sans étiquette, une affirmation reprend une fiche modèle de ce dépôt, qui cite ses propres sources.

## 1. Vue système de la F100

```mermaid
flowchart LR
    subgraph power["Alimentation"]
        aa["2 × AA"]
        dcin["Entrée DC 3,3 V<br/>centre négatif"]
        pmu["Conversion DC/DC<br/>[À VÉRIFIER]"]
        aa --> pmu
        dcin --> pmu
    end

    subgraph soc["SoC MagicEyes MMSP2 MP2520F"]
        arm920["ARM920T<br/>Linux"]
        arm940["ARM940T<br/>coprocesseur"]
        periph["Contrôleurs intégrés"]
    end

    sdram["SDRAM 64 Mio"]
    nand["NAND 64 Mio"]
    lcd["LCD TFT 3,5 po<br/>320 × 240"]
    tv["Conexant CX25874<br/>encodeur TV"]
    codec["Codec AC’97<br/>Wolfson WM97xx"]
    net2272["PLX NET2272<br/>USB device"]
    sd["Logement SD"]
    keys["Joystick et boutons"]
    spk["Haut-parleurs et casque"]
    usbdev["Prise USB vers PC"]
    ext["Port EXT 24 broches"]

    pmu --> soc
    soc <-->|"bus SDRAM"| sdram
    soc <-->|"bus NAND"| nand
    soc <-->|"bus statique 16 bits"| net2272
    soc -->|"RGB666 parallèle"| lcd
    soc -->|"YCbCr CCIR 656"| tv
    soc <-->|"AC-link"| codec
    soc <-->|"SD/MMC"| sd
    keys -->|"GPIO"| soc
    codec --> spk
    net2272 --> usbdev
    tv -->|"S-Video Y/C"| ext
    codec -->|"audio TV"| ext
    soc <-->|"USB host OHCI, UART0, JTAG"| ext
```

Points à retenir :

- les deux cœurs ARM et presque tous les contrôleurs sont **dans le SoC** ;
- seuls quelques circuits sont **externes** : mémoires, LCD, encodeur TV, codec audio, contrôleur USB device et alimentation ;
- le **port USB device vers le PC** ne passe pas par le SoC : il dépend d’une puce PLX NET2272 placée sur le bus mémoire statique **[SOURCE]** ;
- l’**USB host** du SoC n’a pas de prise sur la console. Il n’est accessible que par le port EXT **[DOC]**.

Le bloc d’alimentation de la F100 n’est documenté nulle part. Le [journal de diagnostic F200](GP2X_F200_hardware_diagnostic.md) montre sur une F200 des convertisseurs boost/buck (ACT6305, ACT6906, LTC3426 probable). On ne peut pas en conclure que la F100 utilise les mêmes **[À VÉRIFIER]**.

## 2. Intérieur du MMSP2

```mermaid
flowchart TB
    subgraph cpu["Domaine processeurs"]
        arm920["ARM920T ~200 MHz<br/>MMU, caches I/D"]
        arm940["ARM940T ~200 MHz<br/>MPU, sans MMU"]
        dual["Interface dual CPU<br/>boîtes aux lettres et IRQ<br/>0xC0003B00"]
        arm920 <--> dual
        dual <--> arm940
    end

    subgraph mem["Contrôleurs mémoire"]
        sdramc["Contrôleur SDRAM, bank A"]
        staticc["Contrôleur statique, bank C<br/>nSCS : NET2272, NAND"]
    end

    subgraph av["Multimédia et affichage"]
        mlc["MLC : mixage des couches<br/>RGB et vidéo"]
        dpc["DPC : synchronisation<br/>et sortie pixels"]
        scaler["Scaler et post-traitement"]
        g2d["Accélérateur 2D"]
        vdec["Processeur vidéo, VLD,<br/>interface MPEG"]
        isp["Capture d’image ISP"]
        mlc --> dpc
    end

    subgraph io["Périphériques"]
        gpio["GPIO A à O"]
        uart["UART 0 à 3"]
        i2c["I²C matériel"]
        ac97["Contrôleur AC’97"]
        sdc["SD/MMC"]
        ohci["USB host OHCI"]
        udc["USB device interne<br/>non utilisé par la F100 [DÉDUIT]"]
        adc["ADC / dalle tactile"]
        misc["Timers, watchdog, RTC,<br/>DMA 16 canaux"]
    end

    intc["Contrôleur d’interruptions<br/>0xC0000800"]

    arm920 --> sdramc
    arm940 --> sdramc
    arm920 --> staticc
    av --> sdramc
    io --> intc
    intc --> arm920
```

Ces blocs correspondent aux registres et sources d’interruption définis par le noyau **[SOURCE]**. Le SoC possède son propre contrôleur USB device (registres à `0xC0001400`). Le noyau F100 utilise pourtant le NET2272 externe, avec `CONFIG_USB_GADGET_NET2272=y`. Nous en déduisons que le bloc USB device intégré n’est pas raccordé ou pas exploité sur la F100 **[DÉDUIT]**.

### Les deux cœurs ne forment pas un SMP

```mermaid
sequenceDiagram
    participant L as Linux sur ARM920T
    participant D as Interface dual CPU
    participant M as SDRAM 0x0300_0000
    participant C as ARM940T

    L->>D: DUALCTRL940 bit 7 = 1, ARM940 maintenu en reset
    L->>M: Copie du code ARM940 dans sa fenêtre de 16 Mio
    L->>D: DUALCTRL940[6:0] = 0x03, banque mémoire de l’ARM940
    L->>D: DUALCTRL940 bit 7 = 0, démarrage de l’ARM940
    C->>M: Exécution à partir de son adresse 0
    C->>D: Écriture D940DATA et DINT, interruption ARM920
    D-->>L: IRQ_DUALCPU (26)
    L->>D: Écriture D920DATA, interruption ARM940
```

Cette séquence découle de `proto_dualcpu.c` et `hardware.h` **[SOURCE]** :

- l’ARM940T voit une **fenêtre de 16 Mio**. Le bit 7 de `DUALCTRL940` le maintient en reset ;
- les bits 6 à 0 du même registre sélectionnent la banque physique, ici `0x03` ;
- les deux cœurs échangent des messages par les registres `D920DATA`, `D940DATA`, `DINT920/940` et `DPEND920/940`.

Le placement exact du code dans cette fenêtre dépend du logiciel et n’est pas fixé par le matériel. Le module `mmsp2_dualcpu` est d’ailleurs compilé en module (`=m`).

## 3. Carte mémoire physique de la F100

Le noyau F100 active `CONFIG_MMSP2_SHADOW_ENABLE=y`. Dans ce mode, la SDRAM est vue à l’adresse physique `0x0000_0000` **[SOURCE]**. Sans ce mode, elle apparaît à `0x8000_0000`. Les périphériques statiques changent aussi d’adresse selon ce mode.

### Répartition des 64 Mio de SDRAM

```mermaid
flowchart TB
    r0["0x0000_0000 à 0x01FF_FFFF : 32 Mio<br/>RAM gérée par Linux"]
    r1["0x0200_0000 à 0x02FF_FFFF : 16 Mio<br/>zone tampon PA_BUFFER_BASE, hors Linux"]
    subgraph r2["0x0300_0000 à 0x03FF_FFFF : fenêtre ARM940, 16 Mio"]
        a["+0x000000 : 1 Mio<br/>code et données dual CPU"]
        b["+0x100000 : 2,5 Mio<br/>framebuffer FB0"]
        c["+0x380000 : 2,5 Mio<br/>framebuffer FB1"]
        d["+0x600000 : 0,5 Mio<br/>tampons DMA audio"]
        g["+0x680000 : 0,5 Mio<br/>écart non attribué"]
        e["+0x700000 : 3 Mio<br/>tampons caméra et scaler"]
        f["+0xA00000 : 6 Mio<br/>non attribués dans hardware.h"]
    end
    r0 --- r1 --- r2
```

| Adresse physique | Taille | Usage dans le noyau r376 | Statut |
|---|---:|---|---|
| `0x0000_0000` | 32 Mio | Seule banque déclarée à Linux, par `fixup_mmsp2` et `MP2520F_MEM_SIZE` | **[SOURCE]** |
| `0x0000_0100` | — | Paramètres de démarrage ARM transmis par le bootloader (`BOOT_PARAMS`) | **[SOURCE]** |
| `0x0080_0000` | — | `RAMDISK_DN_ADDR`, adresse de chargement d’un ramdisk | **[SOURCE]** ; usage réel par le bootloader **[À VÉRIFIER]** |
| `0x0200_0000` | 16 Mio | `PA_BUFFER_BASE`, mappé à `0xF700_0000` | **[SOURCE]** ; usage précis **[À VÉRIFIER]** |
| `0x0300_0000` | 16 Mio | Fenêtre ARM940, mappée à `0xF400_0000` | **[SOURCE]** |
| `0x0310_0000` | 2,5 Mio | `PA_FB0_BASE` | **[SOURCE]** |
| `0x0338_0000` | 2,5 Mio | `PA_FB1_BASE` | **[SOURCE]** |
| `0x0360_0000` | 0,5 Mio | `PA_SOUND_DMA_BASE` | **[SOURCE]** |
| `0x0368_0000` | 0,5 Mio | Écart laissé par `hardware.h` avant `PA_CAM_BASE` | **[SOURCE]** |
| `0x0370_0000` | 3 Mio | `PA_CAM_BASE` | **[SOURCE]** |

Cela explique pourquoi un journal de démarrage F100 annonce **32 Mio** à Linux alors que la console en possède 64. Pour un nouveau firmware, la moitié haute de la RAM est **une décision logicielle** et non une limite matérielle. Un noyau moderne pourra la récupérer s’il gère autrement les framebuffers et l’ARM940T **[DÉDUIT]**.

Le framebuffer se trouve **dans la fenêtre de l’ARM940T**. Des homebrews historiques utilisaient l’ARM940T et écrivaient directement dans cette zone. C’est une contrainte de compatibilité si le nouveau firmware veut faire tourner d’anciens binaires **[DÉDUIT]**.

### Espaces d’entrées-sorties

| Physique | Virtuel noyau | Contenu |
|---|---|---|
| `0xC000_0000` | `0xF000_0000` | Registres des périphériques du SoC, fenêtre de 64 Kio |
| `0xE000_0000` | `0xF600_0000` | Espace « FIO » du SoC |
| `0x8800_0000` | — | NET2272 sur `nSCS2`, défini par `BASE_USB` dans `net2272.c` |
| `0x8940_0000` | `0xFE00_0000` | Registres « CPLD shadow » : état SD et CF |
| `0x8980_0000` | `0xFE10_0000` | Interruptions externes : détection de carte |
| `0x9C00_0000` | `0xFC00_0000` | Fenêtre de commande NAND |
| `0xA000_0000` à `0xBC00_0000` | divers | PCMCIA/CF et IDE, hérités de la carte d’évaluation et sans connecteur sur la F100 **[DÉDUIT]** |

Toutes les adresses de ce tableau sont **[SOURCE]** (`hardware.h`, `generic.c`, `net2272.c`). Le machine type porte le nom `MMSP2_MDK`. Le noyau GP2X dérive donc du kit de développement MagicEyes, ce qui explique les espaces CF et IDE inutilisés.

### Registres des périphériques à `0xC000_xxxx`

| Offset | Bloc | Exemple de registre |
|---|---|---|
| `0x0000` | DMA | `DMAINT` |
| `0x0800` | Contrôleur d’interruptions | `SRCPEND`, `INTMASK`, `INTOFFSET` |
| `0x0900` | Horloges et gestion d’énergie | `SYSCLKEN`, `FPLLSETV` |
| `0x0A00` | Timer et watchdog | `TCOUNT`, `TMATCH0` |
| `0x0C00` | RTC | `RTCTSET`, `RTCTCNT` |
| `0x0D00` | I²C matériel | `IICCON` |
| `0x0E00` / `0x0F00` | AC’97 : contrôle et registres du codec | `AC_CTL`, `AC_REG_BASE` |
| `0x1020` et suivants | GPIO | `GPIOxALTFNLOW`, niveaux des broches |
| `0x1200` | UART 0 à 3 | `ULCON0`, `UTRSTAT0` |
| `0x1400` | USB device intégré | `FUNC_ADDR_REG` |
| `0x1800` | Unités vidéo, dont le FDC | `DFDC_CNTL` |
| `0x3800` / `0x3A00` | Contrôleurs SDRAM et bank statique | `MEMCFGX`, `MEMCFG` |
| `0x3B00` | Interface dual CPU | `D920DATA`, `DCTRL940` |
| `0x4600` | ADC et dalle tactile | `TPC_ADCCON` |

Source : `mmsp2-regs.h` **[SOURCE]**. Ce tableau sert de point d’entrée. La référence complète reste le manuel MMSP2 de MagicEyes, indexé par le [GP2X Wiki archivé](https://web.archive.org/web/20080723135020/http://wiki.gp2x.org/wiki/Hardware_Documentation) **[DOC]**.

## 4. Chaîne d’affichage

```mermaid
flowchart LR
    fb["Framebuffers RGB 16 bpp<br/>FB0 et FB1 en SDRAM"]
    yuv["Plans vidéo YUV<br/>décodeur, scaler"]
    mlc["MLC<br/>couches, color key,<br/>mise à l’échelle"]
    dpc["DPC<br/>timings, horloge pixel"]
    lcd["LCD 320 × 240<br/>RGB666, HSYNC, VSYNC, DE"]
    cx["CX25874<br/>configuré en I²C logiciel"]
    sv["Port EXT<br/>S-Video Y et C"]

    fb --> mlc
    yuv --> mlc
    mlc --> dpc
    dpc -->|"mode LCD"| lcd
    dpc -->|"mode TV : CCIR 656<br/>720 × 240 NTSC, 720 × 288 PAL"| cx
    cx --> sv
```

Détails relevés dans `mmsp2fb.c` et `mmsp2_cx25874.c` **[SOURCE]** :

- le framebuffer est en **RGB 16 bits**, mais le **bus vers la dalle est en RGB666** (18 bits). Le DPC convertit à la sortie ;
- l’horloge pixel du LCD F100 est `UCLK / 10`, avec `UCLK` ≈ 96,8 MHz. Elle se situe donc vers **9,7 MHz** **[DÉDUIT]** ;
- en mode TV, le DPC émet du **YCbCr CCIR 656** sur horloge externe. L’encodeur CX25874 est configuré par **I²C logiciel** (bit-banging GPIO) ;
- la configuration F100 sélectionne `CONFIG_MACH_MMSP2_DTK4`, ce qui place `SCL` sur `GPIO_B1` et `SDA` sur `GPIO_B0` **[SOURCE]** ;
- la mise sous tension de la dalle F100 suit l’ordre `GPIO_H1` (VGH) → `GPIO_H2` (rétroéclairage) → `GPIO_B3` (reset LCD), avec des pauses de 100 µs ;
- le code F200 lit `GPIO_I12` pour distinguer deux dalles, « ODT » et « LG Philips », avec des timings différents. Le code F100 ne fait pas ce test.

Un nouveau firmware devra reproduire cette séquence d’alimentation et ces timings. Aucun pilote Linux moderne ne la contient aujourd’hui à notre connaissance **[À VÉRIFIER]**.

## 5. Audio

```mermaid
flowchart LR
    dma["DMA audio<br/>tampon 0x0360_0000"]
    ac97c["Contrôleur AC’97<br/>0xC0000E00"]
    codec["Codec Wolfson WM97xx<br/>noyau : wm9710 ;<br/>journal : WM9711/WM9712"]
    amp["Amplification<br/>[À VÉRIFIER]"]
    spk["2 haut-parleurs"]
    hp["Jack casque 3,5 mm"]
    ext["Port EXT broches 2 et 3"]

    dma --> ac97c
    ac97c <-->|"AC-link"| codec
    codec --> amp
    amp --> spk
    codec --> hp
    codec --> ext
```

Le pilote `mp2520f-ac97.c` publie ses registres sous le nom `wm9710`. Les journaux historiques cités dans la [fiche F100](composants-gp2x-f100.md#audio) parlent d’un WM9711 ou WM9712. Seul le marquage de la puce tranchera **[À VÉRIFIER]**. Le chemin entre codec, amplificateur, haut-parleurs et détection du casque n’est pas documenté.

## 6. Entrées utilisateur et GPIO

Le pilote `mmsp2-key.c` est compilé dans le noyau F100 (`CONFIG_MMSP2_KEY=y`). Selon son en-tête, il provient du noyau GPH 4.1.0. Il lit chaque contrôle sur une broche GPIO dédiée, sans matrice **[SOURCE]** :

| Contrôle | GPIO | Contrôle | GPIO |
|---|---|---|---|
| Haut | `M0` | `START` | `C8` |
| Haut-gauche | `M1` | `SELECT` | `C9` |
| Gauche | `M2` | `L` | `C10` |
| Bas-gauche | `M3` | `R` | `C11` |
| Bas | `M4` | `A` | `C12` |
| Bas-droite | `M5` | `B` | `C13` |
| Droite | `M6` | `X` | `C14` |
| Haut-droite | `M7` | `Y` | `C15` |
| Clic du joystick | `D11` | `VOL+` / `VOL−` | `D7` / `D6` |

Le joystick de la F100 fournit **huit contacts directionnels distincts**. Les diagonales sont des lignes à part et non des combinaisons de deux directions. Cela explique le comportement particulier du joystick sur les jeux qui attendent une croix à quatre directions **[DÉDUIT]**.

Autres GPIO relevés **[SOURCE]** :

| GPIO | Fonction dans le noyau r376 |
|---|---|
| `H4` | Voyant de batterie faible (`mmsp2_batt.c`, `mmsp2fb.c`) |
| `H1`, `H2`, `B3` | Alimentation VGH, rétroéclairage et reset de la dalle LCD |
| `B0`, `B1` | I²C logiciel vers le CX25874 |
| `B2` | Mise en veille des E/S de l’encodeur TV |
| `B4` à `B7` | VSYNC, HSYNC, DE et horloge de la dalle LCD |
| `I10`, `J11`, `J12`, `K1`, `K5` | `nSCS2`, écriture, lecture, `DACK` et `DREQ` du NET2272 |
| `J14` | Interruption du NET2272 |
| `I9` | `nSCS1` en fonction alternative (`mdk.c`) |

La tension de la batterie est lue par l’**ADC intégré** au bloc tactile `TPC` (`mmsp2_batt.c`). La F200 réutilise ce même bloc pour sa dalle tactile (`mmsp2_ts.c`) **[SOURCE]**.

## 7. USB

```mermaid
flowchart LR
    subgraph console["Console F100"]
        soc["MMSP2"]
        net["PLX NET2272<br/>USB 2.0 device<br/>0x8800_0000, nSCS2"]
        mini["Prise USB vers PC"]
        soc <-->|"bus statique 16 bits,<br/>DMA DREQ1/DACK1,<br/>IRQ GPIO J14"| net
        net <--> mini
    end
    pc["Ordinateur"]
    mini <-->|"Mass storage, RNDIS,<br/>gadgetfs selon firmware"| pc

    subgraph extside["Port EXT"]
        hostp["USBH1+ et USBH1−<br/>broches 10 et 9"]
    end
    soc -->|"OHCI USB 1.1"| hostp
    hostp --> board["Cradle ou breakout<br/>fournit le VBUS 5 V"]
    board --> dev["Clavier, souris, réseau,<br/>Bluetooth selon pilote"]
```

- côté **device**, la configuration F100 active `CONFIG_USB_GADGET_NET2272=y` et `CONFIG_USB_GADGET_DUALSPEED=y`, ainsi que les gadgets Ethernet/RNDIS, stockage de masse et gadgetfs en modules **[SOURCE]** ;
- côté **host**, `CONFIG_USB_OHCI_MMSP2=m` charge un contrôleur OHCI full-speed. Le VBUS doit venir de l’accessoire, comme l’explique la [référence du port EXT](gp2x-port-ext-reference.md#alimentation-usb-host) **[SOURCE]**, **[DOC]**.

## 8. Interruptions

```mermaid
flowchart TB
    intc["Contrôleur d’interruptions<br/>0xC0000800, 32 sources"]
    arm["ARM920T IRQ"]
    intc --> arm

    disp["0 DISP"] --> intc
    timer["5 TIMER"] --> intc
    dma["9 DMA, 16 sous-canaux"] --> intc
    uart["10 UART, 4 × TX/RX/ERR/MODEM"] --> intc
    usbh["13 USBH"] --> intc
    sdi["14 SD"] --> intc
    rtc["16 RTC"] --> intc
    adc["17 ADC"] --> intc
    ac97["19 AC97"] --> intc
    gpio["23 GPIO, banques A à O"] --> intc
    dual["26 DUALCPU"] --> intc
    video["12 SCALER, 29 VIDEO"] --> intc
```

Les sources DMA, UART et GPIO sont **démultiplexées** par le noyau en sous-IRQ (`IRQ_DMA_SUB`, `IRQ_UART_SUB`, `IRQ_GPIO_x`). Le NET2272, par exemple, arrive par la sous-IRQ `GPIO_J(14)`. Liste complète : `irqs.h` **[SOURCE]**.

## 9. Démarrage et NAND

```mermaid
flowchart LR
    pwr["Mise sous tension"]
    boot["Bootloader U-Boot MMSP2<br/>partition 0 : 512 Kio"]
    kern["Noyau Linux 2.4<br/>partition 1 : 1,125 Mio"]
    param["Paramètres<br/>partition 2 : 384 Kio"]
    rootfs["Système de fichiers<br/>partition 3 : reste de la NAND"]
    sd["Carte SD<br/>applications"]

    pwr --> boot
    boot -->|"charge"| kern
    boot -.->|"lit"| param
    kern -->|"root=/dev/mtdblock3"| rootfs
    rootfs --> sd
```

Ce découpage est la table statique de `drivers/mtd/nand/mp2520f.c` en r376. Elle ne s’applique que si la NAND mesure exactement 64 Mio. Son analyse détaillée se trouve dans le dépôt `gp2x_neovibe`, document `docs/reference/historical-baseline.md` **[SOURCE]**.

Le mécanisme de premier démarrage n’est pas élucidé : boot interne du SoC, lecture de la NAND et éventuel mode de démarrage par carte SD **[À VÉRIFIER]**. C’est le **verrou principal** d’un firmware non persistant, comme l’indique le [plan de modernisation, jalon J4](plan-modernisation-open2x-buildroot.md#j4--démontrer-un-chemin-dessai-sans-écriture-nand).

**Ne pas écrire dans la NAND** à partir de ces valeurs. Voir les avertissements des [sources techniques](sources-techniques-migration-f100.md).

## 10. Comparaison des modèles

```mermaid
flowchart TB
    subgraph mmsp2["Famille MMSP2 MP2520F — ARMv4T"]
        f100["F100<br/>joystick 8 contacts,<br/>sans tactile"]
        f200["F200 / F200(B)<br/>croix et tactile résistif,<br/>dalles ODT ou LG Philips"]
    end
    subgraph pollux["Famille Pollux VR3520F — ARMv5TEJ"]
        wiz["Wiz<br/>OLED 2,8 po, NAND 1 Gio,<br/>batterie Li-Po"]
        caanoo["Caanoo<br/>LCD 3,5 po tactile, 128 Mio DDR,<br/>joystick analogique"]
    end
    f100 -->|"même SoC, même carte mémoire"| f200
    f200 -.->|"rupture : autre SoC, ISA et pilotes"| wiz
    wiz -->|"même SoC, cartes différentes"| caanoo
```

| Élément | F100 | F200 | Wiz | Caanoo |
|---|---|---|---|---|
| SoC | MMSP2 MP2520F | MMSP2 MP2520F | Pollux VR3520F | Pollux VR3520F |
| Cœurs | ARM920T et ARM940T | ARM920T et ARM940T | ARM926EJ-S | ARM926EJ-S |
| Jeu d’instructions | ARMv4T | ARMv4T | ARMv5TEJ | ARMv5TEJ |
| RAM | 64 Mio SDRAM | 64 Mio SDRAM | 64 Mio DDR | 128 Mio DDR |
| NAND | 64 Mio | 64 Mio | 1 Gio | ~128 Mio |
| Entrée directionnelle | Joystick numérique 8 contacts | Croix | Croix | Joystick analogique |
| Tactile | Non | Résistif, ADC du SoC | Oui | Résistif |
| USB device | NET2272 externe | Selon révision **[À VÉRIFIER]** | Intégré | Intégré |
| Alimentation | 2 AA ou DC 3,3 V | 2 AA ou DC 3,3 V | Li-Po interne | Li-Po interne |

Conséquences pour le firmware :

- un même **noyau MMSP2** peut viser la F100 et la F200 si la révision est détectée à l’exécution. Le code historique le fait déjà avec `GPIO_I12` pour la dalle F200 ;
- la **Wiz et la Caanoo** demandent un portage distinct : autre SoC, autre jeu d’instructions et autres pilotes. Seules les couches utilisateur portables peuvent être partagées.

Le chemin USB device de la F200 n’a pas été vérifié dans les sources pour cette page.

## 11. Ce que cela implique pour le nouveau firmware

| Sujet | Contrainte matérielle | Conséquence de conception |
|---|---|---|
| Jeu d’instructions | ARM920T = ARMv4T, sans instructions ARMv5, sans FPU | Toolchain ciblant `armv4t` ; flottants en émulation logicielle (`CONFIG_FPE_NWFPE` historique) |
| Mémoire | 64 Mio physiques, dont 32 Mio rendus à Linux en r376 | Choisir une nouvelle carte mémoire en tenant compte des framebuffers et de la fenêtre ARM940 |
| Affichage | RGB666, timings propriétaires, séquence GPIO | Pilote DRM/fbdev à écrire à partir de `mmsp2fb.c` |
| USB device | NET2272 sur bus statique | Le pilote Linux moderne `net2272` existe en amont ; sa variante de bus local reste à adapter et valider **[À VÉRIFIER]** |
| Coprocesseur | ARM940T sans MMU, démarré par le firmware | Décider : ignoré, service dédié (audio, vidéo) ou ABI de compatibilité historique |
| Démarrage | Bootloader en NAND, boot SD non démontré | Prioriser l’accès série UART0 et un chemin d’essai sans écriture NAND |
| Console série | UART0 sur les broches 22/23 de l’EXT, 3,3 V ; 115200 8N1 par défaut dans le noyau | Prévoir une breakout et un adaptateur 3,3 V avant tout essai |

## 12. Inconnues à lever en priorité

1. **Démarrage** : rôle de la ROM interne du MMSP2, conditions du boot SD et version du bootloader installé.
2. **Alimentation F100** : convertisseurs, rails, séquencement et mesure de la batterie.
3. **Codec audio** : WM9710, WM9711 ou WM9712, et chemin d’amplification.
4. **Dalle LCD F100** : référence exacte, avec `TS35ND2501` signalé par la communauté, et contrôleur éventuel.
5. **Différences First Edition, Normal Edition et MK2** sur la carte, notamment la broche 19 `nRESET` de l’EXT.
6. **Manuel MMSP2** : retrouver une copie et l’archiver avec son empreinte, pour ne plus dépendre du seul code noyau.

## Sources

### Code source primaire, Open2X SVN r376

Fichiers lus en lecture seule le 17 décembre 2026 sous `trunk/kernel/linux-open2x-2.4.26_FW2-3/`, avec leurs empreintes SHA-256 :

| Fichier | SHA-256 |
|---|---|
| [`.config.f100`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/.config.f100) | `6fc74988525db5bff42b696dc4c58fbdc38d5ec1603d0c16802b16e3d38c2bac` |
| [`include/asm-arm/arch-mmsp2/hardware.h`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/include/asm-arm/arch-mmsp2/hardware.h) | `095c25da2d82e198ea88c4f693a34692aa37db105a695c6433acfdbd7000efa5` |
| [`include/asm-arm/arch-mmsp2/memory.h`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/include/asm-arm/arch-mmsp2/memory.h) | `c50334512178f1b727fa53c9bf97191cca173b66756230171d4ba5d10f095b0d` |
| [`include/asm-arm/arch-mmsp2/irqs.h`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/include/asm-arm/arch-mmsp2/irqs.h) | `8a846960cb7bbea464841776c0b57776432428020d7650df3a9ddd7fe6f3c86d` |
| [`include/asm-arm/arch-mmsp2/mmsp2-regs.h`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/include/asm-arm/arch-mmsp2/mmsp2-regs.h) | `8385656fb667a9b083279d374d68f55eb12098e297a449b031d412596d38354c` |
| [`include/asm-arm/arch-mmsp2/mdk.h`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/include/asm-arm/arch-mmsp2/mdk.h) | `8c2ea57af195057f86cda41ef15d90870b9cd09840d34189b23e741eae692ca0` |
| [`arch/arm/mach-mmsp2/mdk.c`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/arch/arm/mach-mmsp2/mdk.c) | `4b8fbb3f6add74987cf6ff1115859a41e685335e962778ca4d245e47d72f53ca` |
| [`arch/arm/mach-mmsp2/generic.c`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/arch/arm/mach-mmsp2/generic.c) | `9f6475f74850ba297b01cd9f0c0afaf1adc5b97f840faa7eb33a563d8254c385` |
| [`arch/arm/mach-mmsp2/proto_dualcpu.c`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/arch/arm/mach-mmsp2/proto_dualcpu.c) | `7a6c36bd57a0d980bb1b21131b14142641b65d217e11ce31c1e6d15de7e11682` |
| [`drivers/video/mmsp2fb.c`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/drivers/video/mmsp2fb.c) | `f37a5aec9c29968ca33be503cb4b0f361343b11ba7b5aa9a93e68a5b4232c55f` |
| [`drivers/char/mmsp2-key.c`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/drivers/char/mmsp2-key.c) | `0459846b4edd9194b50bc95ef267e450efe951a87c25db1f9440b550e7f7d542` |
| [`drivers/usb/gadget/net2272.c`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/drivers/usb/gadget/net2272.c) | `f3aed36418f718b9df7d3357fae90d3c6fc2a7273ce780a5b23795cbf33c2560` |
| [`drivers/media/video/mmsp2_cx25874.c`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/drivers/media/video/mmsp2_cx25874.c) | `31511b528f3e074eacae07776fcffddbb680802b00ec835619df33b07c877fcb` |
| [`drivers/sound/mp2520f-ac97.c`](https://svn.code.sf.net/p/open2x/code/!svn/rvr/376/trunk/kernel/linux-open2x-2.4.26_FW2-3/drivers/sound/mp2520f-ac97.c) | `2c5bdc2cde38530c03bc76d7c8d531670f588f8eaf1a85508839b1474f5fad1c` |

Les empreintes de `.config.f100` et `mdk.c` sont identiques à celles relevées indépendamment dans `gp2x_neovibe`.

### Documentation de ce dépôt et sources secondaires

- [Fiche F100](composants-gp2x-f100.md), [fiche F200](composants-gp2x-f200.md), [fiche Wiz](composants-gp2x-wiz.md), [fiche Caanoo](composants-caanoo.md) : caractéristiques et sources par modèle.
- [Référence du port EXT](gp2x-port-ext-reference.md) : brochage historique et domaines électriques.
- [Diagnostic matériel F200](GP2X_F200_hardware_diagnostic.md) : seules mesures électriques réelles disponibles, sur une F200.
- [GP2X Wiki archivé — Hardware Documentation](https://web.archive.org/web/20080723135020/http://wiki.gp2x.org/wiki/Hardware_Documentation) : index des manuels MMSP2, NET2272, CX25874 et codec **[DOC]**.
