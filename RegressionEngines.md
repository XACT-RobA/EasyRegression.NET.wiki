## LinearRegressionEngine

LinearRegressionEngine preprocesses, then performs multiple linear regression on data supplied to it by the user.

### Namespace

`EasyRegression.Core`

### Usage

```cs
using EasyRegression.Core;

...

// Set up input data
double[][] x = _someXData;
double[] y = _someYData;
double[] x0 = _someXDataToPredict;

// Create instance of the linearRegressionEngine
IRegressionEngine linearRegression = new LinearRegressionEngine();

// Create a training model from the x training data and y data
var trainingModel = new TrainingModel<double>(x, y);

// Train the model with the training data
linearRegression.Train(trainingModel);

// Predict value y0 based on input x0
double y0 = linearRegression.Predict(x0);

// Serialise regression engine to json string
string serialised = linearRegression.Serialise();

// Deserialise json string to LinearRegressionEngine instance
IRegressionEngine deserialised = LinearRegressionEngine.Deserialise(serialised);
```

### Properties

### Methods

`public void SetPreprocessor(IPreprocessor preprocessor)`  
Takes a user defined preprocessor instance and replaces the auto-generated preprocessor instance.

`public void SetOptimiser(IOptimiser optimiser)`  
Takes a user defined optimiser instance and replaces the auto-generated `BatchGradientDescentOptimiser`.

`public void Train(Matrix<double> x, double[] y)`  
Preprocess the x data and then train the optimisation model.

`public void Train(Matrix<double?> x, double[] y)`  
Preprocess the nullable x data and then train the optimisation model.

`public double Predict(double[] input)`  
Predict a y value from an input data point.

`public double Predict(double?[] input)`
Predict a y value from an input data point with some missing (null) data.

`public override string Serialise()`
Create a serialised Json string from the regression engine so the trained model can be recreated later on. This Json can be stored in a database or text file as the user sees fit.

`public static LinearRegressionEngine Deserialise(string data)`
Create an instance of the `LinearRegressionEngine` from the serialsed Json string. This method is static, so can be used without instantiating the class.