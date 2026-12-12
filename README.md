# TraceKit: Educational OSINT Toolkit

A small Kali Linux toolkit that runs several public-source tools against
one phone number and builds an HTML report.

## Tools used
- phonenumbers (Python): validity, region, carrier, timezone
- PhoneInfoga: public search links and number metadata
- Ignorant: checks which sites a number is registered on
- Google dorks: manual searches for public mentions

## Setup

Easiest way:

    git clone https://github.com/odnath/tracekit.git
    cd tracekit
    chmod +x *.sh
    ./install.sh

Manual setup:

    # 1. System packages
    sudo apt update
    sudo apt install -y python3-venv pipx git curl whois dnsutils \
      libimage-exiftool-perl theharvester whatweb wafw00f sslscan \
      dnsrecon mat2 binwalk poppler-utils
    pipx ensurepath

    # 2. Phone number library
    python3 -m venv venv && venv/bin/pip install phonenumbers

    # 3. Python tools (each installed once)
    pipx install ignorant
    pipx install holehe
    pipx install maigret
    pipx install sherlock-project
    pipx install socialscan
    pipx install user-scanner
    pipx install ghunt
    pipx install h8mail
    pipx install social-analyzer
    pipx install instaloader

    # 4. PhoneInfoga
    mkdir -p tools && cd tools
    bash <(curl -sSL https://raw.githubusercontent.com/sundowndev/phoneinfoga/master/support/scripts/install)
    sudo install ./phoneinfoga /usr/local/bin/phoneinfoga
    cd ..

    # 5. Blackbird
    git clone https://github.com/p1ngul1n0/blackbird.git tools/blackbird
    cd tools/blackbird && python3 -m venv venv && venv/bin/pip install -r requirements.txt
    cd ../..

Open a new terminal, then run `./tracekit.sh`.

## Usage
    ./run.sh +<countrycode><number>

Results are saved in `output/<number>_<date>/`, including `report.html`.

## What this lab shows
A phone number alone reveals public metadata and online footprint only.
It does not reveal a person's name, address, or live location.

## Ethics and legal disclaimer
- Use only on your own number or numbers whose owners gave written consent.
- Do not use this to stalk, harass, or profile anyone.
- In India, processing personal data without consent may violate the
  DPDP Act 2023 and the IT Act 2000.
- Never publish the `output/` folder.

## Extended toolkit (menu)
Run `./tracekit.sh` for a menu covering:
- Email: Holehe
- Username: Sherlock, Maigret
- Domain: theHarvester, whois, dig
- File metadata: ExifTool
- SpiderFoot web UI (optional)

Install extras:
    pipx install holehe
    pipx install sherlock-project
    sudo apt install -y theharvester libimage-exiftool-perl

Every menu action asks for a consent confirmation. Use only your own
data or data you have written permission to test.

## Instagram profile check (Instaloader)
Menu option 7 reads the public profile data of an Instagram username
(user ID, name, bio, counts). Install with:
    pipx install instaloader
Anonymous access is often rate-limited by Instagram. Use only on your
own account or with written consent. Do not log in with fake accounts.

## Username tools (menu option 8)
Blackbird, Social-Analyzer, Nexfil. The menu skips any tool that is not installed.
Manual web tools: epieos.com, whatsmyname.app
Use only on your own accounts or with written consent.

## Extra tools (menu options 10-12)
- 10 Phone: Veriphone API (key in .env) plus manual Epieos, Truecaller, Sync.me
- 11 Email: EmailRep, GHunt, Mosint, plus manual Have I Been Pwned
- 12 Username: Socialscan, user-scanner, plus manual WhatsMyName and Namechk
Own data or written consent only.

## Combined menu
./tracekit.sh groups tools by input type:
- Phone: phonenumbers, PhoneInfoga, Ignorant, Veriphone (optional key)
- Email: Holehe, EmailRep, GHunt, Mosint
- Username: Sherlock, Maigret, Blackbird, Social-Analyzer, Nexfil, Socialscan, user-scanner
- Full footprint: all three at once, one report
Missing tools are skipped automatically. Own data or written consent only.

## Extra tools (extras.sh)
- Phone: extended phonenumbers data, search links
- Email: MX check, Gravatar, h8mail (own email only)
- Domain: crt.sh, Wayback, whatweb, wafw00f, sslscan, dnsrecon, subfinder, amass
- File: file, strings, binwalk, mat2, pdfinfo
- Instagram: Sherlock/Maigret (Instagram only), manual checklist
- SpiderFoot menu: web UI, CLI passive scan, recon-ng, Maltego
Own data or written consent only.
# tracekit
