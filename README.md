# 3D Milky Way map

An interactive 3D map of our galaxy, at https://captcraig.net/milkyway/

- `index.html` is the map itself.
- `sky/` holds the pictures hung in space, one per Messier object plus 47 Tucanae (`mtuc.jpg`), Omega Centauri (`moc.jpg`) and the Magellanic Clouds (`mlmc.jpg`, `msmc.jpg`). M43 is in M42's picture; M32 and M110 are in M31's. Files named `n`, `i` or `b` and a number are NGC, IC and Barnard objects, such as `n4755.jpg`, the Jewel Box; both halves of the Double Cluster are in `n869.jpg`.
- `card.html` is the small moving preview shown on the captcraig.net home page.

## Data credits

- **Open star clusters:** Hunt & Reffert 2024, from ESA Gaia Data Release 3, by way of the Unified Cluster Catalogue (https://ucc.ar). This work has made use of data from the European Space Agency (ESA) mission Gaia, processed by the Gaia Data Processing and Analysis Consortium (DPAC).
- **Constellation lines:** the "modern" sky culture from Stellarium (https://github.com/Stellarium/stellarium/tree/master/skycultures/modern), licensed CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Changes made: kept the names and line lists, and joined them to star positions, distances and motions from HYG.
- **Asterisms:** 47 patterns from the same Stellarium file, under the same license. The 48th, Mamame, is Craig Nelson's own. Changes made: some names simplified, and the lines joined to HYG stars. Kemble's Cascade uses only the 8 of its 18 stars that are in HYG.
- **Precession:** long-term model of Vondrák, Capitaine and Wallace 2011, computed with ERFA. Star motions come from HYG proper motions and radial velocities, in straight lines; magnitudes are not changed with the date.
- **Pleiades stars:** Li, Pang and Tang 2021, "Pleiades member candidates via STARGO with Gaia EDR3" (https://zenodo.org/records/6336049), licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Changes made: kept sky position, corrected distance, brightness and color, converted to galactic coordinates and rounded. The brightest members, missing from that list, come from HYG with an estimated depth.
- **Stars of nine more nearby clusters,** with the number shown and, after the semicolon, how many of those have an estimated depth: Southern Pleiades (643; 87), Hyades (560; 0), Beehive (1,204; 543), Coma Star Cluster (150; 2), Omicron Velorum Cluster (343; 47), Alpha Persei Cluster (803; 169), Blanco 1 (739; 538), Ptolemy's Cluster, M7 (964; 447), Lambda Orionis Cluster (743; 556). Members are from the Unified Cluster Catalogue (https://ucc.ar; Perren et al. 2023), from Gaia DR3. Distances come from each star's own parallax, with the usual small Gaia correction. Where the parallax is uncertain, they are drawn toward the cluster's center by how uncertain it is, and stars that depend mostly on the center are marked as estimated, nearly all of them faint. Omicron Velorum and Meissa, which that list leaves out, are placed at their clusters' distances. Brightness and color of the brighter stars come from HYG.
- **Nearby stars:** HYG database by David Nash (https://github.com/astronexus/HYG-Database), licensed CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Changes made: kept stars within 500 parsecs plus every star of magnitude 6.5 or brighter, gave the 206 of those with no usable distance a stand-in distance of 1,000 parsecs, converted positions to galactic coordinates, and rounded the values. The adapted star data in `index.html` is shared under the same license.
- **Globular clusters and satellite galaxies:** the object table in galpy, by Jo Bovy (https://github.com/jobovy/galpy).
- **Sizes, flattening, tilt and brightness of the satellite galaxies:** the Local Volume Database, by Andrew B. Pace (The Open Journal of Astrophysics 8, 142, 2025; https://github.com/apace7/local_volume_database, CC0). The stars in each swarm are invented, and so is its depth along the line of sight.
- **Stellar streams:** galstreams, by Cecilia Mateu (https://github.com/cmateu/galstreams).
- **Spiral arm curves:** the NE2001 electron density model of Cordes & Lazio, by way of the mwprop package, scaled to put the Sun 26,700 light-years from the center.

- **Other Messier objects:** positions and sizes from OpenNGC by Mattia Verga (https://github.com/mattiaverga/OpenNGC), licensed CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/); values were rounded, and the Sombrero's disk was flattened to match its nearly edge-on tilt. Distances are approximate, mostly midpoints of the ranges in Wikipedia's List of Messier objects.
- **Other showpieces:** the same catalog, with approximate published distances.
- **Stars that belong to nearby clusters:** 97 more catalog stars in and around these and other nearby clusters, picked out by position, distance and shared motion in the HYG database. The magnitude slider leaves them and the Pleiades alone.
- **Simulated clusters (147 of the 161 globular clusters):** core, half-light and outer radii from the Harris catalog of globular clusters (Harris 1996, 2010 edition), partly by way of clustertools by Jeremy Webb (https://github.com/webbjj/clustertools), with the King (1962) density law. The number of stars drawn follows each cluster's mass. Flattening is included for the few clusters where it is listed.

## Picture credits

Every picture in `sky/` is an adapted cutout: made with the hips2fits service of CDS, Strasbourg (https://alasky.cds.unistra.fr/hips-image-services/hips2fits), then darkened at the background, given soft round edges, and resized.

- **Digitized Sky Survey (DSS2), colored by CDS:** all nebulae except M57 and M76, all open clusters, most globular clusters, the Magellanic Clouds, and M31, M33, M77, M83 and M104, and most of the objects outside Messier's list (the bright centers of the Carina and Tarantula nebulae are restored from its infrared plates, and NGC 6231, where the color is missing, is tinted to match its hot stars). The Digitized Sky Surveys were produced at the Space Telescope Science Institute under U.S. Government grant NAG W-2166. The images are copyright AURA, Caltech, the UK SERC/PPARC (now STFC) and the Anglo-Australian Observatory, and are licensed CC BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/): **free for non-commercial use, with credit, and adapted versions carry the same license.** That applies to these files.
- **Sloan Digital Sky Survey (SDSS DR9):** the other Messier galaxies, NGC 3628, 4565, 4631 and 7331, Stephan's Quintet, and globular clusters M2, M3, M5, M13, M15 and M92. https://www.sdss.org
- **Pan-STARRS1 (PS1):** M57 and M76, and detail inside the burned-out centers of M1, M8, M20 and M27. The PS1 Surveys were made possible through contributions of the institutions listed at https://outerspace.stsci.edu/display/PANSTARRS
- **The Jewel Box (`n4755.jpg`): ESO/Y. Beletsky**, from the Very Large Telescope (https://www.eso.org/public/images/eso0940a/), licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Changes made: resized, turned 1.6 degrees to put north up, and darkened at the edges. It did not come from hips2fits.
- **SDSS** also supplies the center of M42 and M43, and **2MASS** (University of Massachusetts and IPAC/Caltech, funded by NASA and NSF) the shading in the centers of M22, M28, M62, 47 Tucanae and Omega Centauri.

Colors of the nebulae were adjusted to look closer to natural: the surveys use filters that show hydrogen as orange or green.

## What is measured and what is not

Cluster, star, satellite and stream positions come from the catalogs above. The spiral arms are curves from a model. The disk glow and the central bar are drawn by formula so their shapes are easy to see. The pictures of the objects are real, and sit at their real place and size. Pictures of nebulae and clusters are flat and keep the tilt they have as seen from Earth, so they fade away from Earth's side; the glows of the nebulae are then drawn by formula instead. Pictures of other galaxies always face you, so they look the way they do from Earth wherever you are; their real tilt in space is not shown. Globular clusters show their picture from Earth's direction and a 3D ball of stars from anywhere else, or up close. The individual stars shown inside globular clusters and satellite galaxies are invented; only position, size and overall shape are real.
