# 🐺 LappungCTF Writeups - Mr.Gl1tchNu11's Digital Archives

<div align="center">

```
"The network is vast and infinite... just like the challenges in this CTF."
                                        - Silver Wolf
```

![LappungCTF Banner](https://img.shields.io/badge/Player-Muhamad%20Rizqi%20Wiranyah-orange?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTEyIDJMMTMuMDkgOC4yNkwyMCA5TDEzLjA5IDE1Ljc0TDEyIDIyTDEwLjkxIDE1Ljc0TDQgOUwxMC45MSA4LjI2TDEyIDJaIiBzdHJva2U9IiNmZmZmZmYiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8+Cjwvc3ZnPgo=)
![CTF](https://img.shields.io/badge/CTF-LappungCTF-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)
![First Blood](https://img.shields.io/badge/First%20Blood-10%2F37-gold?style=for-the-badge)

</div>

## 🎯 About This Repository

Welcome to MrGl1tchNu11's digital archives! This repository contains **complete writeups** for the **Lappung Capture The Flag** competition, solved with Silver Wolf's signature hacking style from Honkai Star Rail.

Just like Silver Wolf who excels at infiltrating digital systems and cracking complex codes, these writeups will guide you through an epic journey in the cybersecurity world with a systematic and elegant approach.

## 🌟 Challenge Categories

### 🔐 **Cryptography - Code Breaking Mastery**

1. **Suki** 🩸 - UTF-16LE XOR cipher with symbol encoding
   - Technique: Brute-force XOR key recovery, custom OCR preprocessing
   - Flag: `LappungCTF{Suki_Suk1_5uk1_very_eZ_X0r_suki_5uk1_suk1_...}`

2. **Gate Isekai** 🩸 - RSA with small modulus
   - Technique: Pollard's rho factorization, automated solving
   - Flag: `LappungCTF{G4t3_153k41_is_Op3n_W3lc0m3_t0_i53k41_...}`

3. **Okaimono Market** 🩸 - HMAC-SHA256 voucher forgery
   - Technique: Time-based seed prediction, HMAC reconstruction
   - Flag: `LappungCTF{terima_kasih_sudah_belanja_di_okaimono_market_...}`

4. **Shrine Oracle** 🩸 - Modular arithmetic oracle
   - Technique: Discrete logarithm recovery, AES-CBC decryption
   - Flag: `LappungCTF{Th3_Wh1sp3r_fl4v0r3d_0r4cl3_A3S_CBC}`

5. **Little ~Pony~** - Polynomial evaluation challenge
   - Technique: Binary search root finding, integer arithmetic
   - Flag: `LappungCTF{L1ttl3_p0ny_1_m34n_p0ly_p0lyn0m14l_3v4lu4t1on}`

### 🕸️ **Web Exploitation - Digital Network Infiltration**

1. **Swagger Item** - NoSQL injection in MongoDB API
   - Technique: `$not` operator abuse, parameter tampering
   - Flag: `LappungCTF{it3m_0f_tHe_daY_n0sqli_63ba973c8e}`

2. **Yamlizer** 🩸 - YAML deserialization RCE
   - Technique: `!!python/object/apply` exploitation, filter bypass
   - Flag: `LappungCTF{y4ml_unsaFe_l0adeR_rc3_to_Read_tHe_fLag_...}`

3. **Forbidden Gallery** - Authentication bypass + LFI
   - Technique: Hash cracking, PHP wrapper exploitation
   - Flag: `LappungCTF{t0p_cl3m_w4ifuu_c0mpL373_4s_k44rb1tt_73ba84fe9}`

4. **Employee Portal** - IDOR to SSTI chain
   - Technique: Privilege escalation, Jinja2 template injection
   - Flag: `LappungCTF{id0r_pa5swoRd_chang3_aDmin_ch4in_ef1d4a3}`

### 🔍 **Forensics - Digital Evidence Analysis**

1. **Cursor** - GIF animation steganography
   - Technique: Frame-by-frame pixel tracking, PIL reconstruction
   - Flag: `LappungCTF{you_can_touch_and_see_my_magic_cursor_with_PIL}`

2. **Berlapis** - Multi-layer compression archaeology
   - Technique: Recursive archive extraction (AR, LZOP, ZSTD, CPIO, GZIP, TAR, BZIP2, XZ)
   - Flag: `LappungCTF{THE_FL4G_IS_L4PPUNG_BERLAPI5_L4PI5}`

3. **Memories** - Windows memory dump analysis
   - Technique: Volatility analysis, Python bytecode decompilation, encryption reversal
   - Flag: `LappungCTF{mem0ri3s_w1ll_n3ver_f4de_2f134a}`

4. **Facenook** 🩸 - Browser extension forensics
   - Technique: Chrome extension analysis, Base64 decoding
   - Flag: `LappungCTF{certified_f3sn00ker_appr0ved_13f12}`

5. **gotta catche em all** 🩸 - RDP bitmap cache recovery
   - Technique: Thumbcache analysis, RDP cache stitching
   - Flag: `LappungCTF{i_d1dnt_scr33nsh0t_that_a1337}`

### 🎭 **Miscellaneous - Creative Problem Solving**

1. **Welcome** - Flag discovery in rules
   - Flag: `LappungCTF{Read_Th3_rul3_and_W3lc0m3_t0_LappungCTF2.0}`

2. **Captcha Warrior** - Automated CAPTCHA solving
   - Technique: OCR with Tesseract, image preprocessing, 100 levels automation
   - Flag: `LappungCTF{i_h0pe_u_d0_iT_m4nuaLly_h3h3}`

3. **Command Jail** 🩸 - Python sandbox escape
   - Technique: Command injection via `echo $()`, filter bypass
   - Flag: `LappungCTF{h0w_do_U_kn0w_to_bYpas5_th1s_eCHommand_92b6ae38}`

4. **Bot** 🩸 - WhatsApp bot command discovery
   - Technique: Bot command enumeration, DM exploitation
   - Flag: `LappungCTF{hello_my_name_is_lappu-chan_^^}`

5. **Fate Granblue Order** - RPG game save manipulation
   - Technique: Save file editing, asset extraction, RPGMaker decryption
   - Flag: `LappungCTF{is3ka1e_y0uk0so_3df12c}`

### ⚙️ **Reverse Engineering - Binary Analysis**

1. **Rick Roll** - Obfuscated string deobfuscation
   - Technique: ROR + XOR reversal, little-endian byte reconstruction
   - Flag: `LappungCTF{RickROL_and_XOR_together!}`

2. **ROPAS** - XOR-encrypted flag extraction
   - Technique: Binary constant extraction, XOR decryption
   - Flag: `LappungCTF{Y3s_W3_w0n_c0ngr4t5_b3c4u53_15_3Z}`

3. **Aspek** - Packed binary analysis
   - Technique: Custom packer analysis, zlib decompression, magic byte hunting
   - Flag: `LappungCTF{banyak_aspack_yang_membuat_unpacked_success}`

4. **Luwak** 🩸 - Lua bytecode decompilation
   - Technique: Unluac decompilation, bit rotation reversal
   - Flag: `LappungCTF{Lu4c_P4ssw0rdnya_CRC_1s_m4tch1ng_n0t_lu4c_wh1t3_c0ff33}`

### 🔨 **PWN - Binary Exploitation**

1. **Ret2win** - Classic buffer overflow
   - Technique: Stack overflow, RIP overwrite
   - Flag: `LappungCTF{r3t2win_bas1c_overfl0w_ab389fc46b}`

2. **Magic Potion** - HP variable manipulation
   - Technique: Stack variable overflow, precise value injection
   - Flag: `LappungCTF{Mag1c_poTi0n_bec0me_inVis1ble_d3adLy!}`

3. **Parameter Vault** - ret2win with parameters
   - Technique: Stack argument injection, EIP control
   - Flag: `LappungCTF{ret2win_with_par4ms_r0cks!}`

4. **Bard of Format RPG** - Format string exploitation
   - Technique: Format string read/write primitives, HP manipulation
   - Flag: `LappungCTF{a_b4rd_s0n9_L0v3_rPg_b4ttL3_with_m3loDy_f0rm4t_stRr1nG}`

5. **Kitsune Café** - 32-bit buffer overflow
   - Technique: Classic BOF, function argument injection
   - Flag: `LappungCTF{b0f_c0ff333_ras4_cl4ss1c_ff131}`

### 🌐 **OSINT - Open Source Intelligence**

1. **Jembatan** - Indonesian bridge geolocation
   - Technique: Google Maps analysis, landmark identification
   - Flag: `LappungCTF{4ku_c1nt4_Pr1ng53wu_wuuu!!}`

2. **DNS Hunt** - DNS record enumeration
   - Technique: Certificate transparency logs, TXT record analysis
   - Flag: `LappungCTF{dns_r3c0rd5_h1d3_s3cr3t5_62bc624e}`

3. **Ladang** - Taiwan utility pole geolocation
   - Technique: Utility pole notation system, geoguessr techniques
   - Flag: `LappungCTF{Taiwan_15_a_amaze_country_with_pole_...}`

4. **l4mpun9** - Social media reconnaissance
   - Technique: Multi-platform OSINT (Instagram, LinkedIn, Spotify)
   - Flag: `LappungCTF{tHe_tra1l_leD_m3_To_s0Cm3d_wheRe_l4ppun9ctf_sTill_wh1speRs_...}`

## 🌌 Repository Structure

```
LappungCTF-Vol2.0/
├── pdf/
│   └── [Writeups] LappungCTF Vol 2.0 - Muhammad Rizqi Wiransyah.pdf
└── README.md
```

## 📋 Challenge Overview

| Category                | Solved | Total | Completion Rate |
| ----------------------- | ------ | ----- | --------------- |
| **Cryptography**        | 5      | 5     | 100% ✅         |
| **Web Exploitation**    | 4      | 8     | 50%             |
| **Forensics**           | 5      | 5     | 100% ✅         |
| **Miscellaneous**       | 5      | 5     | 100% ✅         |
| **Reverse Engineering** | 5      | 5     | 100% ✅         |
| **PWN**                 | 5      | 5     | 100% ✅         |
| **OSINT**               | 4      | 5     | 80%             |
| **First Blood**         | 10     | 37    | 27% 🩸          |

---

<div align="center">

**"Every expert was once a beginner. Every pro was once an amateur."**

_Keep hacking, keep learning! 🐺⚡_

[![Star this repo](https://img.shields.io/github/stars/MrGl1tchNu11/LappungCTF-WriteUp?style=social)](https://github.com/MrGl1tchNu11/LappungCTF-WriteUp)
[![Fork this repo](https://img.shields.io/github/forks/MrGl1tchNu11/LappungCTF-WriteUp?style=social)](https://github.com/MrGl1tchNu11/LappungCTF-WriteUp)

_Made with 💜 by MrGl1tchNu11_

</div>
