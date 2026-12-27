# Blorbify

Any 3D model becomes a companion on your desktop. It moves, talks, remembers what you tell it, and keeps your reminders and lists.

## Install

1. Open **[Releases](../../releases/latest)** and download **Blorbify-Setup.exe** (260 MB).
2. Run it. Windows may say "Windows protected your PC", because the file is not signed: click **More info**, then **Run anyway**.
3. Bring in a 3D model of your own. Blorbify comes without any.

Needs Windows 10 or 11 (64-bit) and about 750 MB of room. To talk, Blorbify also fetches a language model (2.7 to 4.4 GB), or uses a cloud service with your own key.

To update, run a newer setup file over the old one. To remove it, go to Windows Settings, Apps. Your companions are kept unless you say otherwise.

This is a beta. If something goes wrong, open an [issue](../../issues) and say what you did and what happened. In the app, "Something is wrong?" writes a report without names, messages or keys that you can paste there.

## Made with the work of others

Blorbify contains many free programs. Their names and licences are in the installed folder: `LICENSE.electron.txt`, `LICENSES.chromium.html`, `resources\python\THIRD-PARTY.txt` and `resources\app\renderer\motions\CREDITS.txt`, with the full texts next to each Python package.

The light voice also uses [phonemizer](https://github.com/bootphon/phonemizer) and [eSpeak NG](https://github.com/espeak-ng/espeak-ng), which are under the GNU General Public License. They are not part of the download: Blorbify fetches them from [PyPI](https://pypi.org) when you turn that voice on.

Movement: 100STYLE by Ian Mason, Sebastian Starke and Taku Komura (CC BY 4.0), and the CMU Graphics Lab Motion Capture Database.

Respect the terms of the models you bring in: many makers do not allow their models to be passed on.
