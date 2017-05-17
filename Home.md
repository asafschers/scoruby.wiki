## Random Forest
### Generating  PMML in R

```R

# Install and require randomForest, r2pmml packages

install.packages('randomForest')
library("randomForest")

library("devtools")

install_github(repo = "jpmml/r2pmml")
library("r2pmml")

# Inspect the Iris dataset
# https://en.wikipedia.org/wiki/Iris_flower_data_set

iris

# Train random forest model from the Iris dataset

iris.rf = randomForest(Species ~ ., data = iris, ntree = 7)

# Generate PMML from Random Forest model 

r2pmml(iris.rf, "iris_rf.pmml")
```

### Classifying in ruby by PMML 

```ruby

random_forest = Scourby.get_model 'random_forest.pmml'
features = {a: 1, b: true, c: 'YES'}
random_forest.predict(features)
random_forest.decisions_count(features)

```

## Gradient Boosted model
### Generating  PMML in R

### Classifying in ruby by PMML 

