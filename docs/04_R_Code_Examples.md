# 04_R_Code_Examples

**Version:** 1.0  
**Author:** Dr Samson Olofinsae  
**Portfolio:** Academic Mentoring Portfolio  

---

# R Code Examples

## Purpose

This document provides selected R code examples explored during academic mentoring sessions. The examples are designed to support learners in developing confidence with R programming, data verification, regression modelling, debugging and statistical interpretation.

The emphasis is not only on running code successfully, but also on understanding how to investigate problems systematically when code does not work as expected.

---

# 1. Checking Whether a Dataset Exists

```r
exists("sdd_pupil_data_archive_2023")
```

Expected output:

```r
[1] TRUE
```

---

# 2. Checking Variable Names

```r
names(sdd_pupil_data_archive_2023)
```

or

```r
colnames(sdd_pupil_data_archive_2023)
```

---

# 3. Checking Whether a Variable Exists

```r
"lonlonely" %in% names(sdd_pupil_data_archive_2023)
"lonlonely1" %in% names(sdd_pupil_data_archive_2023)
```

---

# 4. Searching for Similar Variables

```r
grep("lon", names(sdd_pupil_data_archive_2023), value = TRUE)
```

---

# 5. Checking Whether a Model Exists

```r
exists("model1")
exists("model2")
exists("model3")
```

---

# 6. Model 1

```r
model1 <- lm(
  lifesat ~ cgstat,
  data = sdd_pupil_data_archive_2023,
  na.action = na.omit
)

summary(model1)
```

---

# 7. Model 2

```r
model2 <- lm(
  lifesat ~ cgstat + age1115 + cgppgb + boy,
  data = sdd_pupil_data_archive_2023,
  na.action = na.omit
)

summary(model2)
```

---

# 8. Model 3

```r
model3 <- lm(
  lifesat ~ cgstat + lonlonely + age1115 + boy + cgppgb,
  data = sdd_pupil_data_archive_2023,
  na.action = na.omit
)

summary(model3)
```

Check coding before interpretation:

```r
table(sdd_pupil_data_archive_2023$lonlonely)
```

---

# 9. Displaying Outputs

```r
summary(model1)
summary(model2)
summary(model3)
```

---

# 10. Extracting Adjusted R²

```r
summary(model1)$adj.r.squared
summary(model2)$adj.r.squared
summary(model3)$adj.r.squared
```

---

# 11. Comparing Models

```r
complete_data <- na.omit(
  sdd_pupil_data_archive_2023[, c(
    "lifesat",
    "cgstat",
    "age1115",
    "cgppgb",
    "boy",
    "lonlonely"
  )]
)

model1_cc <- lm(lifesat ~ cgstat, data = complete_data)
model2_cc <- lm(lifesat ~ cgstat + age1115 + cgppgb + boy, data = complete_data)
model3_cc <- lm(lifesat ~ cgstat + lonlonely + age1115 + boy + cgppgb, data = complete_data)

anova(model1_cc, model2_cc, model3_cc)
```

---

# 12. Regression Table

```r
install.packages("stargazer")
library(stargazer)

stargazer(model1, model2, model3, type = "text")
```

---

# 13. Common Errors

## Dataset not found

```text
Error: object 'data_sdd' not found
```

## Variable not found

```text
Error in eval(predvars, data, env) : object 'lonlonely1' not found
```

## Model not found

```text
Error: object 'model2' not found
```

---

# 14. Key Learning Points

1. Verify datasets before modelling.
2. Confirm variable names.
3. Read error messages carefully.
4. Debug systematically.
5. Confirm coding before interpretation.
6. Compare models appropriately.
7. Build understanding, not just working code.

---

# Closing Note

Good R practice is about understanding data, verifying assumptions, diagnosing errors and interpreting outputs responsibly.
