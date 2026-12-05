# 7050_final_project_iaindallas
This includes the R-file, sample data, and readMe file for the FANR 7050 data management and reproducible sciences class final project, as well as their HTML outputs.
This README may be redudant, as all its information is contained on the files provided.


### FANR 7050 Final Project: Iain Dallas 2026
Effects of Seasonal Prescribed Fire on Oak Seedling Growth

This project evaluates the effects of prescribed fire timing on the growth of red oak and white oak seedlings in a greenhouse experiment. Seedling height and ground-line diameter (GLD) were measured monthly across three sampling periods and compared among burn treatments. Harvest were also conducted across the experiment.

included files:

data/
├── sample_data_5050_final_proj_dallas.xlsx
├── final_proj_7050.Rmd
├── final_proj_7050.html
└── README_final_proj_7050.rmd

All used packages:
library(here)
library(tidyverse)
library(dplyr)
library(tidyr)
library(ggplot2)
library(here)
library(janitor)
library(tidyverse)
library(stringr)
library(flextable)
library(lubridate)
library(readxl)
library(knitr)

combined data is the end result data we work use for analysis. Variables are:

ID: Tree number
Species: white oak or red oak
Month: march, april, may
Height: inches, tape measure
GLD: ground line diameter in inches, electronic calipers
Treatment: number 1-4 dictating timing of burn or control classification (1 is march burn, 2 is may burn, 3 is august burn, 4 is control)
Treatment_Group: factor of the treatment numbers as words: March_Burn= 1, May_Burn = 2, August_Burn= 3, and Control_NSC = 4.
Leaf Out?: yes or no whether they have leaves yet
Burn_Status: have they been burnt yet
Harvested: have they been harvested for Non-structural carbohydrate collection yet
comments: comments detail information not able to be easily categorized into codified data systems.
ERC: exposed root collar (soil too low)
Bud_count: count of buds prior to leaf out
Branch_Count: count of branches prior to any growth in 2026
Initial_Scars: initial scars prior to measurement period
Initial_height: inches, tape measure
Initial_gld: initial ground line diameter, inches with electronic calipers
Height_Growth: different in height across repeated measurements, calculated row in inches
GLD_Growth: different in ground line diameter across repeated measurements, calculated row in inches
Size_Class: calculated group, whether or not the intial measurements of height was above or below the median.


General workflow:
1. Imported metadata and measurement datasets.
2. Performed QA/QC and corrected data entry errors.
3. Joined datasets by unique tree ID.
4. Created growth variables.
5. Summarized growth by species and treatment.
6. Visualized treatment effects using ggplot2.
7. Conducted statistical analyses.
8. report writing
9. publish data

Ensure you are knitting to HTML and have all packages installed prior to use. also ensure you change the file structure for arguments to match your personal file structure.
