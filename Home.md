# # MCW_iterativeLasso
Welcome to the MCW_iterativeLasso wiki!
- GOAL: Run iterative lasso on the MCW data set. 

The iterative lasso code was adapted from knowledge and concepts lab github, which can be retrieved from this link: https://github.com/UWKCL/iterativelasso


### intro the MCW dataset:

1200 rows
- 1-900: TrueWords
- 901 - 1200: non-words

- 1-94: TrueAnimals
- 95-240: TrueArtifacts

rowfilter and colfilter are filtered data. In particular, outlying voxels and voxels that never active (always 0) were removed. 
  
**Objectives:**
- classifcation: animals vs. artifacts, animals vs. non-animal words, animals vs. everything else, artifacts vs. non-artifacts words, etc. 



## fMRI meeting 6/1 notes: 

### data for subject1: 
- X = numItems x numVoxels, matrix
- Y = numItems x 1, logical vector  (e.g. 1 = 'animal', 0 = 'non-animal')

### obejctive: Yhat = XB close to Y 
- Since we are using LASSO, many elements in B are going to be zero out

### lambda: sparsity parameter. 
- bigger lambda ~> more zeros
- note that the "best lambda" is unknown 

### outer k folds cross validation
- maximize the "performance" on the test set

### inner k folders cross validation
- tune lambda with respect to the "performance"


### steps: e.g. 
- for every subjects: 
- do 10 folds CV
- with in each fold, try lambda1, lambda2, ..., lambdaN
- and  for each lambda, do 9 folds CV with cvglmnet()



## we might try elastic net 
lasso: sum|B|
ridge: sum(B^2)
elastic net: a * sum|B| + (1-a) * sum(B^2), and a takes value from [0,1]
by combining the penalties from lasso and ridge, the goal is to make the solution sparse but also collect some correlated signals. 

note that when 
- elastic net ~> lasso as a ~> 1 
- elastic net ~> ridge as a ~> 0





### how to run iterative lasso

`iterativelasso.m`: the code that does iterative lasso, core code, we shouldn't need to change it.  


**STEPS: **
- 1. `stub.json` (or `stub.yaml`)
- 2. `expand stub.py stub.json - key`
- 3. `master.json` (or `master.yaml`)
- 4. `setupJobs.py master.json`
 


# parameters file:
it consists a set of parameters that guide the execution of the iterative lasso program 

**notes for `.json` file**
[...] starts and ends an array
matlab has a json parser

**notes for `.yaml` file**
