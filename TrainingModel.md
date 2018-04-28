## TrainingModel

TrainingModel holds x and y data for preprocessing and regression.

### Namespace

`EasyRegression.Core`

### Usage

```cs
using EasyRegression.Core;

...

// Set up input data
double[][] x = _someXData;
double[] y = _someYData;

// Create instance of TrainingModel
var trainingModel = new TrainingModel<double>(x, y);

// Create matrix from x data
var matrix = new Matrix<double>(x);

// Create instance of TrainingModel from matrix
var trainingModel = new TrainingModel<double>(matrix, y);
```

### Properties

`public T[] this[int index] { get; }`  
Allows rows of the x matrix to be accessed by index.

`public Matrix<T> X { get; }`  
Access the x data instance held in the training model.

`public double[] Y { get; }`  
Access the y data instance held in the training model.

`public int Length { get; }`  
Get the length of the data held in the training model.
Returns the length of the x data, but x length must be equal to y length;

### Methods

`public void UpdateX(Matrix<T> x)`  
Update the x instance held by the training model.
New x length must be the same as the old x length.

`public void UpdateY(double[] y)`  
Update the y instance held by the training model.
New y length must be the same as the old y length.

`public void UpdateXAndY(Matrix<T> x, double[] y)`  
Update the x and y instances held by the training model.
New x and new y lengths must be equal.

`public void Filter(IEnumerable<int> indexes)`  
Filter the x and y data by removing data at indexes passed into this method.