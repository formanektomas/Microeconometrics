# Microeconometrics (4EK664)
# Mikroekonometrie  (4EK464)

--- 

**Taught by:**  
[Tomas Formanek](https://insis.vse.cz/auth/lide/clovek.pl?id=46723)     
Department of Econometrics   
Faculty of Informatics and Statistics  
University of Economics, Prague  

## Running the R materials

Open `Microeconometrics.Rproj` in RStudio before running or rendering course materials. Put shared datasets in `data/` and use `{here}` to resolve paths from the project root (`install.packages("here")` if needed).

| Folder | Content |
|---|---|
| [`presentations/`](presentations) | Lecture presentation PDFs |
| [`presentation_codes/`](presentation_codes) | R scripts for figures and examples used in presentations |
| [`data/`](data) | Shared datasets for lectures and R labs |
| [`R_labs/`](R_labs) | R labs grouped by the seven course blocks |

Each block's R labs belong in `R_labs/Block1/` through `R_labs/Block7/`.

--- 

### Requirements and classification  

--- 

### Block 1: Microeconometric models and estimators

+ Linear and generalized linear models  
+ Instrumental variable regression & diagnostic tests  
+ Local regression, regression splines  
+ Generalized addtive models (GAMs)  
+ Simulation methods in microeconometrics, bootstrap, cross-validation  

#### Readings for Block 1 

+ [James et al.: An Introduction to Statistical Learning with Applications in R, chapters 5 - 7, 13](https://www.statlearning.com){:target="_blank"}   
+ [https://m-clark.github.io/generalized-additive-models/application.html](https://m-clark.github.io/generalized-additive-models/application.html){:target="_blank"}   


--- 

### Block 2: Linear mixed effects models 

+ Fixed effects, random effects
+ Longitudinal and hierarchical data  
+ Multilevel and crossed effects
+ Robust inference in LME models

--- 

### Block 3: Treatment effects analysis  

+ Treatment effects analysis: introduction to the topic, assumptions, self-selection problem
+ Average treatment effect (ATE), average treatment effect of the treated (ATET)  
+ Differences in differences (DiD) estimator  
+ Propensity score matching: propensity score, matching methods, diagnostic tests  
+ Regression discontinuity desig: with deterministic and fuzzy thresholds   

**Case studies and applications**  
+ [https://theeffectbook.net/ch-RegressionDiscontinuity.html](https://theeffectbook.net/ch-RegressionDiscontinuity.html){:target="_blank"}  

--- 

### Block 4: Models for binary dependent variables  

+ Logit, probit, marginal effects, diagnostic tests  
+ Confusion matrix, ROC curve  
+ Separated variable problem, marginal effects for models with interaction terms  

--- 

### Block 5: Count data models  

+ Poisson and NB distributions, estimation, diagnostics, controlling for exposure/offset  
+ Zero-inflated and hurdle models

--- 

### Block 6: Multinomial dependent variables  

+ Unordered dependent variables: conditional, multinomial, and mixed logit models, models with hierarchical structure  
+ Ordered dependent variables: estimation methods, marginal effects, interpretation  
+ Discrete choice experiments (DCEs): stated and revealed preferences (basic steps for designing and evaluating DCEs)  


**Case studies and applications**  
+ [Environmental Valuation with Discrete Choice Experiments](https://link.springer.com/book/10.1007/978-3-030-62669-3){:target="_blank"}  
+ [Environmental Valuation with Discrete Choice Experiments in R](https://link.springer.com/book/10.1007/978-3-031-89338-4){:target="_blank"}  

--- 

### Block 7: Other types of limited dependent variables and models

+ Censored and truncated data, Tobit model  
+ Heckit (sample selection models)  


--- 



[Homepage](https://formanektomas.github.io/Microeconometrics/)
