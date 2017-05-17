### Generating Random Forest PMML in R

```R

# Install and require randomForest, r2pmml packages

install.packages('randomForest')
library("randomForest")

library("devtools")

install_github(repo = "jpmml/r2pmml")
library("r2pmml")

# Create random forest model from the Iris dataset

iris.rf = randomForest(Species ~ ., data = iris, ntree = 7)

r2pmml(iris.rf, "iris_rf.pmml")
```