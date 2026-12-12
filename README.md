# 🛡️ PhishShield 🛡️
#### AI/ML Powered Browser Extension

## Research Paper
**"PhishShield: Manifest V3-optimized client-side phishing detection via transpiled random forest inference"**  
Published in *Applied Soft Computing* (Elsevier), [Applied Soft Computing, Volume 208, Article 116977]

- **DOI:** https://doi.org/10.1016/j.asoc.2026.116977
- **Free Access (50 Days):** [ScienceDirect Author Link](https://kwnsfk27.r.eu-west-1.awstrack.me/L0/https:%2F%2Fauthors.elsevier.com%2Fc%2F1oG4k5aecT12j1/1/010201a2668cdd6d-21cf0b4f-0037-42a9-8588-7be7607b8d0c-000000/Ca7Qx5-VFSaBIGryIUWEEEy8sws=473)
- **Permanent Archive:** https://doi.org/10.5281/zenodo.25033579

Running machine learning inside Chrome's Manifest V3 Service Workers comes with strict constraints: cloud APIs add latency and expose browsing data, while in-browser neural runtimes add megabytes of overhead. To solve this, we transpiled an offline-trained 16-feature Random Forest into 365 KB of pure, zero-dependency JavaScript via m2cgen, keeping all URL and DOM inspection local to the browser.

**Key Highlights:**
- Client-side phishing detector built for Chrome Manifest V3 Service Workers.
- Transpiles a 16-feature Random Forest into 365 KB of pure, zero-dependency JavaScript via `m2cgen`.
- Achieves 0.60 ms warm and 2.00 ms cold median browser inference latency.
- Validated on 275k+ URLs (87.30% custom, 92.20% PhiUSIIL, 97.50% ISCX-2016).
- Multi-layer triage reduces false positives by 59.3% on skewed browsing traffic.

> [!IMPORTANT]
> The `Development-Data-Process` folder contains all the necessary material used to develop V3.0. Initial test/trial data was not preserved or archived.

# How to Use ?
1) Open Chrome and Click on Extention.  
     ![step1](images/1.png)

2) Go to manage extention.  
     ![step1](images/2.png)

3) Turn on developer mode.  
     ![step1](images/3.png)

4) Select load unpack.  
     ![step1](images/4.png)

5) Select the PhishShield folder from where u download/clone it.  
     ![step1](images/5.png)

6) You will see the PhishShield in ur extentions.  
     ![step1](images/6.png)

7) You can interact with it from the icon.  
     ![step1](images/7.png)

8) First interface.  
     ![step1](images/8.png)

# Interface
1) Phish.  
     ![step1](images/phish.png)

2) Popup.  
     ![step1](images/popup.png)

3) Safe.  
     ![step1](images/safe.png)

4) Scan.  
     ![step1](images/scan.png)

# Banner & Logo
1) Banner.  
     <img src="./images/Banner.jpg" width="400" />

2) Logo 1.  
     ![step1](images/Logo1.png)
   
2) Logo 2.  
     ![step1](images/Logo2.png)

## License
This project is licensed under the **MIT License**.  
Copyright (c) 2026 The-Real-Virus  
For more details, see the [LICENSE](LICENSE) file.  

# Disclaimer ⚠️
**Educational, Research & Informational Purposes Only:** This extension is provided as a tool/Prototype to assist in identifying potential phishing threats. It is not an absolute guarantee of security. 

**No Liability:** While we strive for accuracy, phishing techniques evolve rapidly. The developers assume no responsibility for:
*   Any damages or data loss resulting from undetected phishing sites.
*   The accidental blocking or flagging of legitimate websites.
*   Any actions taken by the user based on the extension's alerts.

**User Responsibility:** Users should always exercise caution when entering sensitive information online and should not rely solely on this extension for their cybersecurity. Use of this software is at your own risk.
