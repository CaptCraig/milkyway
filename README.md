# 3D Milky Way map

An interactive 3D map of our galaxy, at https://captcraig.net/milkyway/

- `index.html` is the map itself.
- `photos/` holds the pictures shown when an object is selected.
- `card.html` is the small moving preview shown on the captcraig.net home page.

## Data credits

- **Open star clusters:** Hunt & Reffert 2024, from ESA Gaia Data Release 3, by way of the Unified Cluster Catalogue (https://ucc.ar). This work has made use of data from the European Space Agency (ESA) mission Gaia, processed by the Gaia Data Processing and Analysis Consortium (DPAC).
- **Constellation lines:** the "modern" sky culture from Stellarium (https://github.com/Stellarium/stellarium/tree/master/skycultures/modern), licensed CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Changes made: kept the names and line lists, and joined them to star positions, distances and motions from HYG.
- **Precession:** long-term model of Vondrák, Capitaine and Wallace 2011, computed with ERFA. Star motions come from HYG proper motions and radial velocities, in straight lines; magnitudes are not changed with the date.
- **Pleiades stars:** Li, Pang and Tang 2021, "Pleiades member candidates via STARGO with Gaia EDR3" (https://zenodo.org/records/6336049), licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Changes made: kept sky position, corrected distance, brightness and color, converted to galactic coordinates and rounded. The brightest members, missing from that list, come from HYG with an estimated depth.
- **Nearby stars:** HYG database by David Nash (https://github.com/astronexus/HYG-Database), licensed CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Changes made: kept stars within 500 parsecs plus every star of magnitude 6.5 or brighter, gave the 206 of those with no usable distance a stand-in distance of 1,000 parsecs, converted positions to galactic coordinates, and rounded the values. The adapted star data in `index.html` is shared under the same license.
- **Globular clusters and satellite galaxies:** the object table in galpy, by Jo Bovy (https://github.com/jobovy/galpy).
- **Stellar streams:** galstreams, by Cecilia Mateu (https://github.com/cmateu/galstreams).
- **Spiral arm curves:** the NE2001 electron density model of Cordes & Lazio, by way of the mwprop package, scaled to put the Sun 26,700 light-years from the center.

- **Other Messier objects:** positions and sizes from OpenNGC by Mattia Verga (https://github.com/mattiaverga/OpenNGC), licensed CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/); values were rounded, and the Sombrero's disk was flattened to match its nearly edge-on tilt. Distances are approximate, mostly midpoints of the ranges in Wikipedia's List of Messier objects.
- **Simulated clusters (M13 and Omega Centauri):** core radius, concentration and flattening from the Harris catalog of globular clusters (Harris 1996, 2010 edition), with the King (1962) density law.

## Photo credits

- `photos/m45.jpg`: NASA, ESA, AURA/Caltech, Palomar Observatory. Science team: D. Soderblom and E. Nelan (STScI), F. Benedict and B. Arthur (U. Texas), and B. Jones (Lick Obs.). https://commons.wikimedia.org/wiki/File:Pleiades_large.jpg (public domain; resized)
- `photos/m13.jpg`: NASA, ESA, and the Hubble Heritage Team (STScI/AURA). Acknowledgment: C. Bailyn (Yale University), W. Lewin (Massachusetts Institute of Technology), A. Sarajedini (University of Florida), and W. van Altena (Yale University). https://science.nasa.gov/image-detail/m13-xlarge_web/ (cropped slightly and resized)
- `photos/m1.jpg`: NASA, ESA, J. Hester and A. Loll (Arizona State University). https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-1/ (resized)
- `photos/m8.jpg`: NASA, ESA, M. Mutchler (Space Telescope Science Institute); Processing: Gladys Kober (NASA/Catholic University of America). https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-8/ (resized)
- `photos/m16.jpg`: NASA, ESA and the Hubble Heritage Team (STScI/AURA). https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-16/ (resized)
- `photos/m17.jpg`: NASA, ESA, and A. Kraus (The University of Texas at Austin); Processing: Gladys Kober (NASA/Catholic University of America). https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-17/ (resized)
- `photos/m20.jpg`: NASA, ESA and the Hubble Heritage Team (AURA/STScI); Acknowledgment: F. Yusef-Zadeh (Northwestern Univ.). https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-20/ (resized)
- `photos/m27.jpg`: NASA/ESA and the Hubble Heritage Team (STScI/AURA). https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-27/ (resized)
- `photos/m42.jpg`: NASA, ESA, M. Robberto (Space Telescope Science Institute/ESA) and the Hubble Space Telescope Orion Treasury Project Team. https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-42/ (resized)
- `photos/m43.jpg`: NASA, ESA, M. Robberto (Space Telescope Science Institute/ESA) and the Hubble Space Telescope Orion Treasury Project Team. https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-43/ (resized)
- `photos/m57.jpg`: NASA, ESA and the Hubble Heritage (STScI/AURA)-ESA/Hubble Collaboration. https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-57/ (resized)
- `photos/m76.jpg`: NASA, ESA, STScI. https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-76/ (resized)
- `photos/m31.jpg`: NASA, ESA, J. Dalcanton, B.F. Williams and L.C. Johnson (University of Washington), the PHAT team and R. Gendler. https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-31/ (resized)
- `photos/m51.jpg`: NASA, ESA, S. Beckwith (STScI) and the Hubble Heritage Team (STScI/AURA). https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-51/ (resized)
- `photos/m82.jpg`: NASA, ESA, and the Hubble Heritage Team (STScI/AURA); Acknowledgment: J. Gallagher, M. Mountain and P. Puxley. https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-82/ (resized)
- `photos/m104.jpg`: NASA and The Hubble Heritage Team (STScI/AURA). https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-104/ (resized)
- `photos/omega-centauri.jpg`: ESO, CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). https://www.eso.org/public/images/eso0844a/ (resized)

## What is measured and what is not

Cluster, star, satellite and stream positions come from the catalogs above. The spiral arms are curves from a model. The disk glow, the central bar, and the disks of Andromeda and Triangulum are drawn by formula so their shapes are easy to see. The glows of the nebulae and the disks of the other Messier galaxies are drawn by formula from their real position, size and tilt. The individual stars shown inside M13 and Omega Centauri are invented; only the clusters' position, size and overall shape are real.
