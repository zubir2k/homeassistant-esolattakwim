![github](https://github.com/user-attachments/assets/2e1c97c0-6b48-4953-8a32-38f1e9a4d052)

[![GitHub Repo stars](https://raw.githubusercontent.com/zubir2k/homeassistant-esolattakwim/badges/stars.svg)](https://github.com/zubir2k/homeassistant-esolattakwim/stargazers)
[![hacs_badge](https://raw.githubusercontent.com/zubir2k/homeassistant-esolattakwim/badges/hacs-default.svg)](https://github.com/hacs/default)
[![hacs_badge](https://raw.githubusercontent.com/zubir2k/homeassistant-esolattakwim/badges/hacs-integration.svg)](https://github.com/hacs/integration)
[![Download Count](https://raw.githubusercontent.com/zubir2k/homeassistant-esolattakwim/badges/installs.svg)](https://analytics.home-assistant.io/)
[![Buy](https://raw.githubusercontent.com/zubir2k/homeassistant-esolattakwim/badges/belanja-coffee.svg)](https://zubirco.de/buymecoffee)
[![GitHub Release](https://raw.githubusercontent.com/zubir2k/homeassistant-esolattakwim/badges/release.svg)](https://github.com/zubir2k/homeassistant-esolattakwim/releases/)

Assalamu'alaikum

This is an Islamic calendar and Prayer time integration for Malaysia. \
Instead of creating a sensor for each events and prayer time, I thought of using calendar entity instead.

May this be beneficial to all, InshaAllah

![image](https://github.com/user-attachments/assets/f6f2009b-b187-4d3b-905d-7e4b5dc16b1b)


## 🚩 Features
- A full year of JAKIM prayer times stored locally, so day-to-day use needs no internet
- Next year's timetable prefetched in December, so 1 January needs no download
- Takwim/Calendar information from JAKIM
- Prayer time information available as attributes in the calendar entity
- Prayer time format in Datetime UTC (e.g. 2023-07-29T22:01:00+00:00)
- `current` and `next` prayer time indicator available as attribute

## 🕹️ Installation
#### With Marketplace/HACS
[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=zubir2k&repository=homeassistant-esolattakwim&category=integration)

> [!Tip]
> If you are unable to use the button above, manually search for eSolat Takwim in Marketplace/HACS.

#### Manual
1. Copy the `esolattakwim` directory from `custom_components` in this repository and place inside your Home Assistant's `custom_components` directory.
2. Restart Home Assistant
3. Follow the instructions in the `Setup` section

> [!WARNING]
> If installing manually, in order to be alerted about new releases, you will need to subscribe to releases from this repository.

## 📦 Setup
[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=esolattakwim)

> [!Tip]
> If you are unable to use the button above, follow the steps below:
> 1. Navigate to the Home Assistant Integrations page (Settings --> Devices & Services)
> 2. Click the `+ ADD INTEGRATION` button in the lower right-hand corner
> 3. Search for `eSolat Takwim Malaysia`
> 4. Select location zone to your preference

![image](https://github.com/user-attachments/assets/7071de5a-1d22-4f89-9162-02fc1b5a782e)

To change zone later: Settings → Devices & Services → eSolat Takwim Malaysia → Configure.

### How data is kept
The integration downloads your zone's timetable for the whole year once and keeps it in `.storage/esolattakwim.cache`. After that, prayer times, the Hijri date, `current`/`next` and calendar events are all worked out locally.

JAKIM is only contacted when:
- this year's timetable is missing (first setup, a zone change, or a new year without a prefetch);
- the stored year is a week old, to pick up any revision from JAKIM;
- it is December and next year isn't stored yet (tried once a day until JAKIM publishes it);
- the Islamic events list is a week old.

If JAKIM is unreachable, the stored timetable keeps everything working. Removing the integration deletes the stored file.

## 🪄 Prayer Time Markdown Card
I have prepared a markdown card template for this integration.
You may refer to the [Markdown.md](MARKDOWN.md) and copy the markdown codes.

![image](https://github.com/user-attachments/assets/4baee4b0-c824-43eb-8b4f-7d403a9b043b)

## 🪄 Automation Azan Blueprint
[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fzubir2k%2Fhomeassistant-esolattakwim%2Fblob%2Fmain%2Fblueprints%2Fesolat_automation.yaml)

Features:
- Speaker selection
  - Choose either `Google` or `Alexa`
- Mobile Notification
  - Push notification for 15min reminder and during prayer time
- Audio Notification
  - Audio playback based on speaker selection
  - Custom audio for adhan (except for audio announcement that are currently fixed).
- Miscellaneous Audio
  - Morning supplication dua'
  - Takbir during Eidul Fitr and Eidul Adha

> [!Caution]
> **Important Note:** \
> Due to some limitation on the Alexa media playback, I had to make the audio permanent and could not be changed 
> (both announcement and adhan itself). Only applicable to Alexa speaker 🔊

## 🗑️ Removal

1. Go to **Settings > Devices & services**, select **eSolat Takwim**, open the three-dot menu on the entry, and click **Delete**.
2. Open **HACS** (or **Settings > Marketplace** on HA 2026.11+), find **eSolat Takwim**, and select **Remove**.
3. Restart Home Assistant.

## 📢 Disclaimer & Data Source

### Important Notice & Reliability Disclaimer
This integration pulls data directly from the official **e-Solat JAKIM (Department of Islamic Development Malaysia)** portal. However, please note:

- **No Liability:** This integration is a community-driven project provided "as is" without any guarantees. The maintainer is **not solely or legally responsible** for any discrepancies, inaccuracies, delays, or omissions in prayer times or calendar dates.
- **Verify Important Times:** Users are strictly advised to regularly check and verify times against the official **[JAKIM eSolat Portal](https://www.e-solat.gov.my/)** or official local announcements, especially for critical obligations (e.g., fasting, community prayers).
- **Network & Upstream Dependencies:** Synchronization depends on upstream API availability and local network connectivity. Discrepancies caused by unexpected server updates from JAKIM or local server downtime are outside the control of this software.

*By using this integration, you acknowledge and agree that the developer holds no liability for missed schedules or data inaccuracies.*

## 🎖️ Credits
- Takwim and prayer time data are provided by [e-solat](https://www.e-solat.gov.my/) JAKIM (Department of Islamic Development Malaysia)

## 📢 Join us

<a href="https://home-assistant.my/projects.html">
  <picture>
    <source media="(prefers-color-scheme: dark)"
      srcset="https://home-assistant.my/badge/ha-malaysia-dark.png">
    <source media="(prefers-color-scheme: light)"
      srcset="https://home-assistant.my/badge/ha-malaysia.png">
    <img alt="Home Assistant Malaysia"
      src="https://home-assistant.my/badge/ha-malaysia.png" width="220">
  </picture>
</a>
