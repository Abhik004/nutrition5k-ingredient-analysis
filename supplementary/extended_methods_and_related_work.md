# Extended Related Work and Methods detail 


### A. Food computing and Nutrition5k
Food recognition benchmarks such as Food-101 and cross-modal recipe
retrieval focus on category and recipe understanding. Im2Calories estimated
calories from images via segmentation and volume estimation. Nutrition5k
provides cafeteria dishes captured with overhead RGB-D video together with
mass, calories and macronutrients measured by incremental weighing, and
ingredient-level annotations; it is the data source used here. Its
incremental scanning protocol, which (as we observe in the metadata)
produces multiple records per plate, is central to our validation design.

### B. Nutrient profiling systems
The Nutrient-Rich Foods index family scores nutrient density per 100 kcal as
the sum of capped percent daily values of encouraged nutrients minus limited
nutrients; NRF9.3 uses nine encouraged and three limited nutrients.
Nutri-Score is derived from the FSA nutrient profiling algorithm, awarding
negative points for energy, sugars, saturated fat and sodium and positive
points for fibre, protein and fruit/vegetable/legume content. The algorithm
was revised in 2023; throughout this paper "Nutri-Score points" refers to
the 2017 version. Food Compass scores foods on a 1–100 scale using multiple
attribute domains. The Institute of Medicine's Acceptable Macronutrient
Distribution Ranges (AMDR) specify intake ranges of 20–35% of energy from
fat, 45–65% from carbohydrate and 10–35% from protein for adults. To our
knowledge AMDR has not been used as a dish-level scoring rule in image-based
food analysis; we use it as an auditable macronutrient-balance target, not
as a validated health label.

### C. Machine learning prediction of food and recipe healthiness
Trattner and Elsweiler analysed the healthiness of internet-sourced recipes
against international nutritional guidelines and examined the implications
for meal planning and recommender systems. Rokicki et al. studied how recipe
features, social cues and demographics affect the estimation of the
healthiness of online recipes. At the level of individual foods, Menichetti
et al. trained a classifier (FoodProX) to predict the degree of food
processing from nutrient content. Our question is narrower: when the target
score is itself computed from nutrient or ingredient lookups, does
ingredient identity add predictive information beyond macronutrients, and
can an apparent gain be distinguished from the way the target is built?

### D. Food composition databases
USDA FoodData Central integrates Foundation, SR Legacy and Survey (FNDDS)
data. Mapping free-text ingredient names to database records involves
unavoidable proxies (cooked vs. raw, brand vs. generic, species), whose
effects are rarely quantified. We audit this step explicitly.

### E. Validation, leakage and permutation testing
When samples are not independent, random k-fold validation overestimates
generalisation, and selecting hyper-parameters on the same folds as the
final estimate adds further optimism, motivating nested validation.
Comparing two learners across resampled folds violates the independence
assumption of the ordinary paired t-test; Nadeau and Bengio's corrected
resampled t-test inflates the variance accordingly, and Holm's procedure
controls the family-wise error across multiple comparisons. Label-permutation
tests assess whether apparent skill exceeds what the representation can
achieve on structureless targets; we adapt the idea by permuting the
ingredient-to-score mapping, which keeps the dish composition matrix intact.

### F. Learners
We use gradient-boosted trees (XGBoost) as the sole primary learner. An
earlier exploratory experiment, which also used support vector regression,
is reported in the (now removed) Appendix; ridge regression is retained only
as a linear diagnostic.

---

## Extra Methods detail trimmed for space

### Full plate-grouping counts 
"There were 7,771 candidate nested pairs, 3,489 component merges, and 910
merges rejected by the 300 s span limit; 18 placeholder-only scans remained
singletons."

### Full clipping-threshold paragraph
"The final dish-level score file contains six unique analytic dishes that
exceed at least one of the clipping thresholds used for the ridge
macro-preserving null. Four dishes exceed 900 kcal per 100 g, two exceed
100 g fat per 100 g, six exceed 100 g carbohydrate per 100 g, and none
exceed 100 g protein per 100 g. These category counts overlap: the total
number of unique affected dishes is six, not twelve."

### Full list of Nutri-Score rules not applied
"The following rules are not applied: (i) the separate point scales for
beverages; (ii) the cheese exception, under which protein points always
count; (iii) the added-fat rule, which scores saturated fat as a share of
total lipids; and (iv) conversion of points to the A–E letter classes. The
2023 revision of the algorithm is not used."
(The 6-page paper keeps this as a single clause: "we omit the beverage point
scale, the cheese exception, the added-fat rule and the A–E letter
conversion, and use the 2017 (not 2023) version.")
