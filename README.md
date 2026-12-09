# Astra

A Python command-line project for collecting social platform information and producing PDF reports. Platform-specific scripts use browser automation and supporting libraries for Instagram, Facebook, Twitter, and Google workflows.

## Included modules

| Platform | Files |
| --- | --- |
| Instagram | `Astra_Active_Instagram.py`, `Astra_Passive_Instagram.py` |
| Facebook | `Astra_Active_Facebook.py` |
| Twitter | `Astra_Active_Twitter.py` |
| Google | `Astra_Active_Google.py` |

The launcher displays additional menu options whose corresponding scripts are not included. Active and passive labels in the current launcher also differ from the original documentation. Review `main.py` and the selected module before use.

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

## Entry point

`main.py` provides the interactive launcher and dependency check. Platform support depends on the included script, browser compatibility, login state, and current site behavior. Several menu paths require fixes before they can run successfully.

## Responsible use

Use the project for your own accounts or explicitly authorized research. Access is limited by the account's permissions and platform rules. Reports and screenshots may contain personal information and should be handled accordingly.

## Credits and license

Developed by Team Twilight. Distributed under [MIT](LICENSE).
