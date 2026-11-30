# Public Talks

Repository containing content for publicly available talks undertaken since January 2020.

For talks listed but with no link, please contact rsmith@darkpeakanalytics.com.

**Website:** these talks are also published as a searchable website at https://robertasmith.github.io/talks/, with a short bio.

### Adding a talk

The talk list lives in [`_data/talks.yml`](_data/talks.yml), which feeds both the website and the table below.

1. Add the slides PDF to the repository root (if there is one).
2. Add an entry at the top of `_data/talks.yml`, newest first:
   ```yaml
   - title: My talk title
     venue: Conference or institution
     date: '2026-12-01'        # or '2026-12' if the day is unknown
     tags: [R, Shiny]          # reuse existing tags so the filters stay tidy
     links:
       - type: slides
         file: My_Talk_2026.pdf
       - type: video
         url: https://youtu.be/VIDEO_ID
   ```
3. Run `python3 scripts/build_readme.py` to refresh the table below.

To preview the site locally: `bundle install && bundle exec jekyll serve`, then open http://localhost:4000/talks/.

<!-- talks:start -->
| Title | Institution | Date | Link |
| ----- | ----------- | ---- | ---- |
| Gitting Together: Version Control for Health Economic and Trial Analyses with Git, GitHub and R (with Wael Mohammed) | Warwick Clinical Trials Unit, University of Warwick (CHEW seminar) | 26/11/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/Warwick_2026_Gitting_Together.pdf) |
| Git-ing Together: How to use GitHub to collaborate internally and externally | SMDM Open-Source Modeling SIG webinar | 24/11/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/SMDM_SIG_2026_Gitting_Together.pdf) |
| Unlocking Efficiency in HEOR: Automated Reporting and AI Integration (workshop with Carina Behr & Robert Hettle) | ISPOR South Africa Chapter Conference 2026 | 20/10/2026 | [recording](https://www.isporsa.co.za/#/annual-conference) |
| Improving the evidence-base for Health Economic Models with Structured Expert Elicitation (with Lucy Watson) | Young-NVTAG webinar | 16/09/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/Young_NVTAG_2026_Structured_Expert_Elicitation.pdf) |
| Structuring Uncertainty: Why Expert Elicitation is the Key to Robust HEOR Models (with Lucy Watson) | Chronic Diseases and Medical Decision-Making Workshop, University of Chicago | 16/09/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/UChicago_2026_Structured_Expert_Elicitation.pdf) |
| Improving the transparency and usability of health economic models ("Criação de Valor: Perspectiva Europeia nas Tomadas de Decisão em Saúde") | NATS-HIAE webinar, Hospital Israelita Albert Einstein, Brazil | 27/08/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/NATS-HIAE_2026_Transparency_Usability_HE_Models.pdf) |
| assertHE: an R package to improve quality assurance of models | EuHEA 2026, Rotterdam | 17/07/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/assertHE_EuHEA_2026.pdf) |
| R Packages as the New Standard for Health Economic Evaluation | EuHEA 2026, Rotterdam | 16/07/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/R_Packages_EuHEA_2026.pdf) |
| An Introduction to Open-Source Modelling and Version Control for Decision Modelling (short course with Eline Krijkamp, Wael Mohammed, Ron Handels & Xavier Pouwels) | SMDM 2026, Oslo | 28/06/2026 |  |
| Building & Scaling Custom HEOR Modelling Software within Industry (with Yevgeniy Samyshkin, GSK) | R-HTA 2026 Online | 24/06/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/RHTA_2026_Building_Scaling_HEOR_Software_GSK.pdf); [video](https://youtu.be/v_bBgeigws8) |
| Where R we, and where R we going? Results of the R-HTA Expert Elicitation Survey | R-HTA 2026 Online | 23/06/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/RHTA_2026_Expert_Elicitation_Survey_Results.pdf); [video](https://youtu.be/NxHjW7FlrFE) |
| Improving the evidence-base for Health Economic Models with Structured Expert Elicitation (with Lucy Watson) | Delft University of Technology webinar | 09/06/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/Delft_2026_Structured_Expert_Elicitation.pdf) |
| Improving the evidence-base for Health Economic Models with Structured Expert Elicitation (with Lucy Watson) | Modelling Advisory Group (MAG), SCHARR, University of Sheffield | 25/03/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/ScHARR_MAG_2026-03-25_Structured_Expert_Elicitation.pdf) |
| Improving the evidence-base for Health Economic Models with Structured Expert Elicitation (workshop with Lucy Watson) | SCHARR, University of Sheffield | 10/03/2026 | [slides](https://github.com/RobertASmith/talks/blob/master/ScHARR_2026-03-10_Structured_Expert_Elicitation.pdf) |
| Making Health Economic Models Shiny: Our experience helping companies transition from Excel to R & Shiny | R Consortium | 18/11/2025 | [slides](https://r-consortium.org/webinars/Making-Health-Economic-Models-Shiny.pdf); [video](https://www.youtube.com/watch?v=GUf9pzpuX6k) |
| Transparent Health Economic Models with R & Shiny | SMDM Open Source Models SIG | 23/10/2025 |  |
| Geospatial care closer to home: modelling of NHS infrastructure (guest talk with Oliver Dolin) | ScHARR, University of Sheffield | 22/10/2025 | [slides](https://github.com/RobertASmith/talks/blob/master/ScHARR_2025_Geospatial_Care_Closer_to_Home.pdf) |
| assertHE: an R package to improve quality assurance of models | iHEA 2025, Bali | 07/2025 |  |
| Automating Health Economic Evaluation with R (+ genAI) | R-HTA 2025, Queen's University Belfast | 06/06/2025 | [slides](https://github.com/RobertASmith/talks/blob/master/RHTA_2025_Automating_HEE_with_R_genAI.pdf); [workshop materials](https://github.com/r-hta/r-hta-workshop-2025) |
| Flip (to) the Script: Is It Time to Rethink Health Economic Modeling for HTAs? (issue panel) | ISPOR 2025, Montreal | 05/2025 | [slides](https://github.com/RobertASmith/talks/blob/master/ISPOR_2025_Flip_the_Script.pdf) |
| R for the Rest of Us Podcast | R 4 the Rest of Us | 14/01/2025 | [slides](https://github.com/RobertASmith/talks/blob/master/ParkrunResearchOverview.pdf); [podcast](https://rfortherestofus.com/2025/03/podcast-episode-25) |
| Modelling the impact of new parkrun events: efficiency vs equity | University of Chicago | 19/11/2024 | [slides](https://github.com/RobertASmith/talks/blob/master/UIC%20Parkrun%20Talk.pdf); [video](https://www.courses.darkpeakanalytics.com/courses/public-talks) |
| Generative AI for Health Economic Evaluation | iHEA | 14/10/2024 | [slides](https://github.com/RobertASmith/talks/blob/master/IHEA%20Oct24.pdf); [video](https://www.youtube.com/watch?v=WlwRfhHTEXY) |
| Improving the transparency and usability of health economic models | HERC, University of Oxford | 04/07/2024 | [slides](https://github.com/RobertASmith/talks/blob/master/Oxford%20Uni%2004-07-2024.pdf); [video](https://youtu.be/4kLPjIZ4xIs) |
| Generative AI for HEOR: Potential, Challenges, and Future Directions | R-HTA 24 Online | 02/07/2024 | [slides](https://github.com/RobertASmith/talks/blob/master/Generative%20AI%20for%20HEOR_%20Potential%2C%20Challenges%2C%20and%20Future%20Directions.pdf); [video](https://youtu.be/qe6h8j6XiRo) |
| assertHE: R model reviewer | R-HTA 24 Sheffield | 28/06/2024 | [slides](https://github.com/RobertASmith/talks/blob/master/RHTA24-assertHE%20%281%29.pdf); [video](https://www.youtube.com/watch?v=wr8-w-6QGno) |
| assertHE: HTA R model review | DSMC Meeting, Erasmus MC | 29/05/2024 | [slides](https://github.com/RobertASmith/talks/blob/master/assertHE_ErasmusMC_290524.pdf) |
| Automating health economic evaluation with R | Sheffield R Users, Sheffield, UK | 18/01/2024 | [slides](https://github.com/RobertASmith/talks/blob/master/Automating%20HTA%20with%20R.pdf) |
| Introduction to R | School of Medicine and Population Health, University of Sheffield | 29/09/2023 | [website](https://darkpeakanalytics.com/) |
| R shiny for health economic evaluation | PenTAG | 27/09/2023 | [website](https://darkpeakanalytics.com/) |
| GitHub for Academic Collaboration | OPENfest University of Sheffield | 04/09/2023 | [slides](https://github.com/RobertASmith/talks/blob/master/GitHub%20for%20academic%20collaboration%20UoS.pdf) |
| A Random Walk Down West Street: Projects & Placements | ScHARR Summer School | 14/08/2023 | [slides](https://github.com/RobertASmith/talks/blob/master/ScHARR%20Summer%20School%20Talk.pdf) |
| Methods for data science to make health economic models more usable: user and application programming interfaces | Wellcome Trust PhD programme | 21/06/2023 | [slides](https://github.com/RobertASmith/talks/blob/master/Wellcome%20Student%20Talk.pdf) |
| R Packages for health economic evaluation: A tutorial | R-HTA | 09/06/2023 | [slides](https://github.com/RobertASmith/talks/blob/master/R%20Packages%20for%20health%20economic%20evaluation_%20A%20tutorial.pdf); [video](https://www.youtube.com/watch?v=YzRAuRXJ04k) |
| Advances in Health Economics & Data Science | Lumanity | 31/05/2023 | [slides](https://github.com/RobertASmith/talks/blob/master/Lumanity_230531.pdf) |
| Living Health Economic Evaluation (with R) | NICE Technical Forum | 16/05/2023 | [slides](https://github.com/RobertASmith/talks/blob/master/NICE_Living_HTA_R.pdf) |
| Advances at the intersection of health economics & data science | R-LMIC Workshop University College London | 20/01/2023 | [slides](https://github.com/RobertASmith/talks/blob/master/RLMIC_230120.pdf) |
| Version Control in RStudio | University of Exeter PENTAG | 03/01/2023 | [slides](https://github.com/RobertASmith/talks/blob/master/PENTAG_GitHubHE_230103.pdf) |
| Automating Health Economic Evaluation with plumber and GitHub Actions | EARL - Tower Hotel London | 07/09/2022 | [slides](https://github.com/RobertASmith/talks/blob/master/Automating%20HTA%20with%20R%20-%20EARL_London_Aug22.pdf); [video](https://videos.ctfassets.net/k26sw1bgepr3/XJB3NcW4QvS0SJWvmYunx/8b1d2e066dd5d64fa39a86477764ba18/EARL2022-Stream_1_Robert_Smith.mp4) |
| parkrun analytics | University College London | 21/06/2022 | [slides](https://github.com/RobertASmith/talks/blob/master/parkrunUCLstudents.pdf) |
| Living HTA: Automating HTA with R | R-HTA Conference | 21/05/2022 | [slides](https://github.com/RobertASmith/talks/blob/master/Living%20HTA%20May22.pdf); [video](https://www.youtube.com/watch?v=hqQV9jdCRyg) |
| Living HTA: Automating HTA with plumber | ScHARR Guest Lecture | 18/05/2022 | [slides](https://github.com/RobertASmith/talks/blob/master/Living%20HTA%20May22.pdf) |
| The potential of RShiny User Interfaces to Support Health Economic Decision Making | R-HTA LMIC Conference | 23/02/2022 | [slides](https://github.com/RobertASmith/talks/blob/master/R-HTA%20LMIC%20Conference%20RS%20230222.pdf) |
| Making Erasmus MC Shiny | Erasmus MC | 01/02/2022 | [slides](https://github.com/RobertASmith/talks/blob/master/Making%20Erasmus%20MC%20Shiny.pdf) |
| Rise and Shiny: A new dawn for HTA | R-HTA conference | 01/07/2021 | [slides](https://github.com/RobertASmith/talks/blob/master/Rise%20and%20Shiny%2C%20a%20new%20dawn%20for%20HTA.pdf) |
| The University of Sheffield Open Research Award 2021 | University of Sheffield | 25/10/2021 | [slides](https://github.com/RobertASmith/talks/blob/master/Open%20Research%20Award.pptx.pdf) |
| The greatest possible impact: The Wellcome Trust and open research | University of Sheffield | 25/06/2021 |  |
| The greatest possible impact: The Wellcome Trust and open research | University of Leeds | 17/06/2021 | [slides](https://github.com/RobertASmith/talks/blob/master/Open%20Research%20Wellcome%20Trust%20Leeds%202021.pdf) |
| Valuing premature deaths averted vs life years saved in the WHO HEAT | World Health Organization HEAT Expert Advisory Group | 10/03/2021 |  |
| Wellcome blog. Ready to run: Community participation in parkrun. Blog here | Wellcome | 20/11/2020 | [slides](https://blog.wellcomeopenresearch.org/2020/11/20/ready-to-run-community-participation-in-parkrun-in-england/) |
| Making Health Economics Shiny | NHS-R conference | 11/11/2020 | [slides](https://github.com/RobertASmith/talks/blob/master/NHS-R%20Presentation.pdf); [video](https://www.youtube.com/watch?v=Pl66-h5UXgI) |
| Open Research with the Wellcome Trust | Sheffield University Library | 20/10/2020 | [slides](https://github.com/RobertASmith/talks/blob/master/Open%20Research%20Wellcome%20Trust.pdf) |
| parkrun research collaboration (24:00 - 40:00) | 'Free Weekly Timed' podcast | 27/08/2020 | [blog](https://blog.wellcomeopenresearch.org/2020/11/20/ready-to-run-community-participation-in-parkrun-in-england/); [podcast](https://withmenow.libsyn.com/wiout-yarkshire-accents-now-jogs-fogs-and-hearing-dogs) |
| ScHARR, University of Sheffield | ScHARR, University of Sheffield | 10/08/2020 | [app](https://r4scharr.shinyapps.io/intro/#section-session1) |
| Use of R for Health Research | R-HTA University College London | 26/06/2020 | [website](https://r-hta.org/tutorial/markov_models_shiny/) |
| Making Health Economic Evaluation Models Shiny (workshop) | University of Sheffield | 28/02/2020 | [slides](https://github.com/RobertASmith/talks/blob/master/RShiny%20for%20Health%20Economics%20ScHARR%20Feb20.pdf) |
| R for decision science | Sheffield | 04/02/2020 | [slides](https://github.com/RobertASmith/talks/blob/master/Decision%20Science%20RSheffield.pdf) |
<!-- talks:end -->

## Figures

Several figures have also been used extensively throughout the presentations. Feel free to use with the citation provided:

| Name                                      | Citation             |
| ----------------------------------------- | -------------------- |
| [RShiny App layout](https://github.com/RobertASmith/healthecon_shiny/blob/master/Tutorial/shiny_function_app.png)   | Smith RA and Schneider PP. Making health economic models Shiny: A tutorial. Wellcome Open Res 2020, 5:69 (https://doi.org/10.12688/wellcomeopenres.15807.2) |
| [Living HTA Process](https://github.com/RobertASmith/plumberHE/blob/main/app_files/www/process_diagram2.jpg)        | Smith RA, Schneider PP and Mohammed W. Living HTA: Automating Health Economic Evaluation with R. Wellcome Open Res 2022, 7:194 (https://doi.org/10.12688/wellcomeopenres.17933.2) |
| [Current Process](https://github.com/RobertASmith/talks/blob/master/HTA_current.PNG)                 | Smith RA, Schneider PP and Mohammed W. Living HTA: Automating Health Economic Evaluation with R [version 2; peer review: 2 approved]. Wellcome Open Res 2022, 7:194 (https://doi.org/10.12688/wellcomeopenres.17933.2) |
| [Future  Process](https://github.com/RobertASmith/talks/blob/master/HTA_future.PNG)                  | Smith RA, Schneider PP and Mohammed W. Living HTA: Automating Health Economic Evaluation with R [version 2; peer review: 2 approved]. Wellcome Open Res 2022, 7:194 (https://doi.org/10.12688/wellcomeopenres.17933.2) |
