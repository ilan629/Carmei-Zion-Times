# Carmei Zion Times

This week's prayer times for Beit Knesset Carmei Zion (בית כנסת כרמי ציון), Kiryat Gat, published automatically from the shul's weekly flyer.

- **Web page:** https://ilan629.github.io/Carmei-Zion-Times/
- **Calendar feed (iPhone, Google Calendar, Home Assistant):** https://ilan629.github.io/Carmei-Zion-Times/carmei-zion.ics
- **Raw data (JSON):** https://ilan629.github.io/Carmei-Zion-Times/carmei-zion.json

## How it gets here

Each week the flyer image is read by [carmei-zion-flyer-parser](https://github.com/ilan629/carmei-zion-flyer-parser), which uses Claude vision and then validates every time. Only the prayer times are published here, never the flyer's announcements. The files in this repo are written by that pipeline, so please don't edit `index.html`, `carmei-zion.ics` or `carmei-zion.json` by hand.

For Home Assistant sensors, use the [Carmei Zion Times integration](https://github.com/ilan629/ha-carmei-zion).

Times are as printed on the shul's weekly flyer. Always double-check with the shul.
