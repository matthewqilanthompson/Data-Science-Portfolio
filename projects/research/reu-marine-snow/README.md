# Microbial Abundance on Marine Snow in the Deep Ocean

**NSF Research Experiences for Undergraduates (REU), Maryland Sea Grant (Horn Point Laboratory, University of Maryland Center for Environmental Science)** · Summer 2022, extended into a year-long Honors thesis at Gallaudet University (2022-2023)

**[Read the poster (PDF)](./REU-Marine-Snow-Poster-Thompson.pdf)** · **[Read the honors thesis at Gallaudet](https://ida.gallaudet.edu/honors_capstones/97/)**

## The question

Marine snow, the sinking flakes of organic debris in the ocean, carries carbon and microbes to deep water. Do bacteria on these particles become less abundant with depth, and are smaller particles more heavily colonized than larger ones?

## The data and what I did

- **Samples:** stored, frozen samples from a 2019 research cruise to the East Pacific Rise (AT42-09), covering depths from 4 m at the surface to 2,369 m in a hydrothermal plume. I processed and counted the samples; I did not collect them at sea.
- **Lab work:** processed and counted 63 sample tubes with DAPI staining and epifluorescence microscopy, and recorded the cell counts normalized to the volume filtered.
- **Data:** managed and analyzed the dataset in R and Excel, and corrected each count against negative controls.
- **Writing:** wrote the REU project proposal, then extended the summer project into an Honors thesis and this poster.

## What I found

<table>
<tr>
<td width="50%" valign="top"><img src="./images/fig3-abundance-by-depth.png" alt="Bacterial abundance by depth, colored by sampling site and sized by particle size"><br><sub>Figure 3 from the poster: abundance by depth, colored by sampling site and sized by particle size</sub></td>
<td width="50%" valign="top"><img src="./images/fig4-abundance-by-particle-size.png" alt="Box plots of corrected bacteria concentration for each particle size class"><br><sub>Figure 4 from the poster: corrected bacteria concentration by particle size</sub></td>
</tr>
</table>

- **Particle size:** no correlation between particle size and microbial abundance. That contradicted the hypothesis that smaller particles carry more bacteria.
- **Depth:** abundance was highest near the surface and fell until about 300 m, then rose again at greater depths, where nutrients are scarcer.
- **The mismatch:** I flagged that the deep-ocean measurements did not match the conclusions of a published study (Bergauer et al. 2018), and named possible reagent contamination as one explanation.

## The Honors thesis (2023)

I extended the summer project into a year-long Honors thesis at Gallaudet University, *Analysis of Microbial Abundance on Marine Snow in the Deep Ocean*.

What the thesis added:

- **The counting method in full.** Cells were counted on a known fraction of a 10 × 10 counting grid, ten times per sample, then scaled up to the whole filter area and divided by the volume filtered to give cells per mL. I did the calculations in Excel and rebuilt the figures in R.
- **How particle size affected the comparison.** In their February 2023 Chesapeake Bay preprint, Cram and colleagues found more microbes in the smaller particle-size classes. My counts were similar across classes. I considered whether the difference arose because the Chesapeake Bay team adjusted for the width of each size class and I used the counts without that adjustment. The study appeared in *Environmental Microbiology* in January 2024. [Read the accepted manuscript in the NOAA repository (PDF).](https://repository.library.noaa.gov/view/noaa/62205/noaa_62205_DS1.pdf)
- **A revised conclusion about contamination.** My summer abstract judged most counts higher than the negative controls and likely real. Re-analyzing for the thesis, I found the negative controls held about a quarter of the counts in the particle samples, and more than a few deep-water samples. I concluded that at least some of the data needed re-analyzing with clean reagents before any final interpretation.

The most useful thing the thesis taught me was to let a control change my conclusion.

## Limits, and what I would change

- Possible reagent contamination means the deep-water counts may be inflated.
- Particle sizes were not normalized for their logarithmic spacing, which may hide a size effect.
- The poster recommends stricter reagent cleaning, more replicates per sample and shorter analysis timeframes.

**Tools:** R · Excel · epifluorescence microscopy · DAPI staining
