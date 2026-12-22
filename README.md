# 3D Milky Way map

An interactive 3D map of our galaxy, at https://captcraig.net/milkyway/

- `index.html` is the whole map in one file.
- `card.html` is the small moving preview shown on the captcraig.net home page.

## Data credits

- **Open star clusters:** Hunt & Reffert 2024, from ESA Gaia Data Release 3, by way of the Unified Cluster Catalogue (https://ucc.ar). This work has made use of data from the European Space Agency (ESA) mission Gaia, processed by the Gaia Data Processing and Analysis Consortium (DPAC).
- **Nearby stars:** HYG database by David Nash (https://github.com/astronexus/HYG-Database), licensed CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Changes made: kept stars within 500 parsecs, converted positions to galactic coordinates, and rounded the values. The adapted star data in `index.html` is shared under the same license.
- **Globular clusters and satellite galaxies:** the object table in galpy, by Jo Bovy (https://github.com/jobovy/galpy).
- **Stellar streams:** galstreams, by Cecilia Mateu (https://github.com/cmateu/galstreams).
- **Spiral arm curves:** the NE2001 electron density model of Cordes & Lazio, by way of the mwprop package, scaled to put the Sun 26,700 light-years from the center.

## What is measured and what is not

Cluster, star, satellite and stream positions come from the catalogs above. The spiral arms are curves from a model. The disk glow, the central bar, and the disks of Andromeda and Triangulum are drawn by formula so their shapes are easy to see.
