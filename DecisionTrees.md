# Decision Trees

Decision trees attempt to split data on characteristics that yield the most information gain as a result of each split.

In other words, the algorithm determines which split yields the most data on an individual attribute and reiterates the process on each subset created from splitting the dataset on the given attribute. In the table below, each row is a sample, where each column corresponds to an attribute that the decision tree might use for

Decision trees can be implemented via several layers of IF-ELSE statements.

For example, let's take the following dataset in order to determine whether, or not, the weather is permitting to play a game of golf:

Outlook  | Temperature | Humidity | Windy | Play?
:------- | :---------: | :------: | :---: | :---:
Sunny    | 85          | 85       | FALSE | FALSE
Sunny    | 80          | 90       | TRUE  | FALSE
Overcast | 83          | 78       | FALSE | TRUE
Rain     | 70          | 96       | FALSE | TRUE
Rain     | 68          | 80       | FALSE | TRUE
Rain     | 65          | 70       | TRUE  | FALSE
Overcast | 64          | 65       | TRUE  | TRUE
Sunny    | 72          | 95       | FALSE | FALSE
Sunny    | 69          | 70       | FALSE | TRUE
Rain     | 75          | 80       | FALSE | TRUE
Sunny    | 75          | 70       | TRUE  | TRUE
Overcast | 72          | 90       | TRUE  | TRUE
Overcast | 81          | 75       | FALSE | TRUE
Rain     | 71          | 80       | TRUE  | FALSE

Notice that not all possible values are defined for each variable (Temperature Humidity, etc.).

Looking at our data, we can see that every sample for `Overcast` yields a TRUE result. This quality leads to `Overcast` being a good candidate to initially split the data on.

Running this dataset through the C5.0 algorithm yields the following tree:
```
Outlook = overcast: 1 (4)
Outlook = rain:
:...Windy = FALSE: 1  (3)
:   Windy = TRUE:  0  (2)
Outlook = sunny:
:...Humidity <= 75: 1 (2)
    Humidity >  75: 0 (3)
```
Or in a graphical manner:
![A graphical representation of the decision tree created using the above dataset.](img/sample_decision_tree.png "A graphical representation of the decision tree created using the above dataset.")

Essentially, this decision tree tells us under what circumstances we should consider playing golf, based on the input dataset table.

The decision tree captures the logic as follows:

* **IF** the `Outlook` is that the weather will be `Overcast`, **THEN** play golf.  
+ ELSE  
 + **IF** `Outlook` is that the weather forecast is `Rain`, **THEN** check to see if it is `Windy`.  
   * **IF** it is `WINDY`, **THEN** do not play golf.  
   + ELSE  
     * **IF** it is not `Windy`, **THEN** play golf.  
     * ELSE  
       * **IF** `Outlook` is that the weather will be `Sunny`, **THEN** check the `Humidity`.  
         * **IF** `Humidity` is greater than 75, **THEN** do not play Golf.  
         * ELSE `Humidity` is less than or equal to 75, **THEN** play golf.

In pseudocode, this can also be represented as:
```c
bool shouldPlayGolf()
{
	switch (Outlook)
	{
		case Overcast:
			return true;
		case Rain:
			if (Windy)
				return false;
			else
				return true;
		case Sunny:
			if (Humidity > 75)
				return false;
			else
				return true;
	}
}
```  

If we rearrange the dataset table and highlight the features based on what we've gotten from the decision tree, we can see where the algorithm split on each of the attributes of the sample set:
![The above dataset with relevant information highlighted to denote the features used in the decision tree.](img/sample_dataset_highlighted.png "The above dataset with relevant information highlighted to denote the features used in the decision tree.")

Notice that no branches utilized the `Temperature` attribute - the algorithm was not able to find a meaningful way to split the data on this characteristic and is, therefore, left out of the decision-making process.


## Decision Trees In R

### Installing R Packages
To install a package (library) in R, all you need to do is type the following on the terminal in R:
```r
install.packages("<package_name>")
```
where 'package_name' is the name of the package to install.

#### Installing C5.0 Package
To install the C5.0 package, type:
```r
install.packages("C50")
```

#### Installing rpart Package
To install the rpart package, type:
```r
install.packages("rpart")
```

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
