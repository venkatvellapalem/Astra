<div align="center">

# Astra

A command-line research project that collects your own social platform data and writes it to PDF reports.

[![License: MIT](https://img.shields.io/badge/license-MIT-2463EB?style=flat-square)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/venkatvellapalem/Astra?style=flat-square&color=2463EB)](https://github.com/venkatvellapalem/Astra/commits/main)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-348A20?style=flat-square&logo=selenium&logoColor=white) ![Geckodriver](https://img.shields.io/badge/Geckodriver-A33B12?style=flat-square&logo=firefoxbrowser&logoColor=white) ![ReportLab](https://img.shields.io/badge/ReportLab-555555?style=flat-square)

<a href="#setup"><img src="https://img.shields.io/badge/Setup-2463EB?style=for-the-badge" alt="Setup" height="28"></a>
<a href="#responsible-use"><img src="https://img.shields.io/badge/Responsible%20use-14243D?style=for-the-badge" alt="Responsible use" height="28"></a>

</div>

## Included modules

| Platform | Files |
| --- | --- |
| Instagram | `Astra_Active_Instagram.py`, `Astra_Passive_Instagram.py` |
| Facebook | `Astra_Active_Facebook.py` |
| Twitter | `Astra_Active_Twitter.py` |
| Google | `Astra_Active_Google.py` |

> [!NOTE]
> This is an unfinished research project. The launcher displays additional menu options whose corresponding scripts are not included. Active and passive labels in the current launcher also differ from the original documentation. Review `main.py` and the selected module before use.

## Setup

Use Python 3, Firefox, and a compatible Geckodriver installation.

```bash
git clone https://github.com/venkatvellapalem/Astra.git
cd Astra
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS or Linux, or `.venv\Scripts\Activate.ps1` in Windows PowerShell.

```bash
python -m pip install -r requirements.txt
```

Update hard-coded browser driver paths in the platform scripts to match your machine. The Google module requires separately configured GHunt access. Some launcher paths expect local credential files; review the source for the selected module and keep those files outside version control.

## Run it

`main.py` provides the interactive launcher and dependency check. Platform support depends on the included script, browser compatibility, login state, and current site behavior. Several menu paths require fixes before they can run successfully.

## Responsible use

Use the project for your own accounts or explicitly authorized research. Access is limited by the account's permissions and platform rules. Reports and screenshots may contain personal information and should be handled accordingly.

## Credits and license

Developed by Team Twilight. Distributed under [MIT](LICENSE).
