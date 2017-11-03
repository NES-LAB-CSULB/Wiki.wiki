# Decision Trees

Decision trees can be implemented via several layers of IF-ELSE statements.

## Decision Trees In R

### Installing R Packages
To install a package (library) in R, all you need to do is type the following on the terminal in R:
```r
install.packages("<package_name>")
```
where 'package_name' is the name of the package to install.

### Example Code
The following examples are taken from [Non-Linear Classification in R with Decision Trees](https://machinelearningmastery.com/non-linear-classification-in-r-with-decision-trees/).
#### Running C4.5 in R
```R
# load the package
library(RWeka)
# load data
data(iris)
# fit model
fit <- J48(Species~., data=iris)
# summarize the fit
summary(fit)
# make predictions
predictions <- predict(fit, iris[,1:4])
# summarize accuracy
table(predictions, iris$Species)
```

#### Running CART in R
```R
# load the package
library(rpart)
# load data
data(iris)
# fit model
fit <- rpart(Species~., data=iris)
# summarize the fit
summary(fit)
# make predictions
predictions <- predict(fit, iris[,1:4], type="class")
# summarize accuracy
table(predictions, iris$Species)
```

#### Running PART in R
```R
# load the package
library(RWeka)
# load data
data(iris)
# fit model
fit <- PART(Species~., data=iris)
# summarize the fit
summary(fit)
# make predictions
predictions <- predict(fit, iris[,1:4])
# summarize accuracy
table(predictions, iris$Species)
```

#### Random Forest
```R
# load the package
library(randomForest)
# load data
data(iris)
# fit model
fit <- randomForest(Species~., data=iris)
# summarize the fit
summary(fit)
# make predictions
predictions <- predict(fit, iris[,1:4])
# summarize accuracy
table(predictions, iris$Species)
```

#### Gradient Boosted Machine
```R
# load the package
library(gbm)
# load data
data(iris)
# fit model
fit <- gbm(Species~., data=iris, distribution="multinomial")
# summarize the fit
print(fit)
# make predictions
predictions <- predict(fit, iris)
# summarize accuracy
table(predictions, iris$Species)
```

#### C5.0
```R
# load the package
library(C50)
# load data
data(iris)
# fit model
fit <- C5.0(Species~., data=iris, trials=10)
# summarize the fit
print(fit)
# make predictions
predictions <- predict(fit, iris)
# summarize accuracy
table(predictions, iris$Species)
```

Here is a sample that Tim wrote a while back to perform the processing on actual car data:
```R
#require the C5.0 library
#  use 'install.packages("C50")' to install otherwise
require(C50)

# seed the random number generator
set.seed(98125)

# the number of randomized training samples to use
training_count <- 70

# get the data from the csv file
vehicles <- read.table( file="vehicle_data.csv", header=TRUE, sep="," )

# createa random numbering based off of the number of data entries
random_order <- runif(nrow(vehicles))

# get a randomized ordering of vehicle data
rvehicles <- vehicles[order(random_order),]

# run C5.0 on the data
v1 <- C5.0(rvehicles[1:training_count ,-1],rvehicles[1:training_count ,1])

# display a summary of the C5.0 output
summary(v1)

# use the remaining data set (training_count+) to check the performance of the decision tree
prediction <- predict(v1,rvehicles[training_count+1:nrow(vehicles),])

# show the confusion matrix of the prediction
table(rvehicles[training_count+1:nrow(vehicles),1], prediction)

# plot the decision tree
plot(v1)
```


## References
+ [Non-Linear Classification in R with Decision Trees](https://machinelearningmastery.com/non-linear-classification-in-r-with-decision-trees/)
 * Explains how to implement several decision tree algorithms in R
+ [R talks to Weka about Data Mining](https://www.r-bloggers.com/r-talks-to-weka-about-data-mining/)
 * describes how to utilize Weka and R together while implementing a J48 call from within R
+ [A good introduction to Decision Trees](https://www.dezyre.com/data-science-in-r-programming-tutorial/decision-tree-tutorial)
* [Using C5.0 in R](http://connor-johnson.com/2014/08/29/decision-trees-in-r-using-the-c50-package/)
* [C5.0: An Informal Tutorial](http://www.bowdoin.edu/~echown/courses/370/tutorial.html)
* \[PDF Warning\][Clasification Using C5.0](https://static1.squarespace.com/static/51156277e4b0b8b2ffe11c00/t/51e7e42ce4b0fd2e32684bca/1374151724529/user_C5.0.pdf)
* [Basic Machine Learning - Decision Trees](http://www.lac.inpe.br/~rafael.santos/Docs/R/CAP386/IntroML-DecTree.html)