## Preprocessor

The preprocessor performs various actions on input data to prepare it for optimisation.

### Namespace
`EasyRegression.Core.Preprocessing`

### Usage

```cs
using EasyRegression.Core;
using EasyRegression.Core.Preprocessing;

...

// Set up input data
double[][] x = _someXData;
double[] y = _someYData;

// Create TrainingModel from input data
var trainingModel = new TrainingModel<double>(x, y);

// Create new Preprocessor instance with default parameters
var preprocessor = new Preprocessor();

// Preprocess training model
var preprocessedData = preprocessor.Preprocess(trainingModel);

// Set up testing data
double[] testX = _someTestingData;

// Preprocess testing data using same parameters as the input data
double[] preprocessedTestX = preprocessor.Reprocess(testX);
```

### Properties

### Methods

`public void SetDataPatcher(IDataPatcher dataPatcher)`  
Sets the data patcher instance to a user-defined data patcher.

`public void SetDataFilter(IDataFilter dataFilter)`  
Sets the data filter instance to a user-defined data filter.

`public void SetDataExpander(IDataExpander dataExpander)`  
Sets the data expander instance to a user-defined data expander.

`public void SetDataSmoother(IDataSmoother dataSmoother)`  
Sets the data smoother instance to a user-defined data smoother.

`public TrainingModel<double> Preprocess(TrainingModel<double> input)`  
Preprocesses the input training model using the defined data preprocessing plugins.

`public TrainingModel<double> Preprocess(TrainingModel<double?> input)`  
Preprocesses the (nullable) input training model using the defined data preprocessing plugins.

`public double[] Reprocess(double[] input)`  
Reprocesses the input (testing) data using the same parameters as were calculated with, and used by, the training model.

`public double[] Reprocess(double?[] input)`  
Reprocesses the (nullable) input (testing) data using the same parameters as were calculated with, and used by, the training model.

`public string Serialise()`  
Create a serialised Json string from the preprocessor so the same preprocessing parameters can be recreated later on. This Json can be stored in a database or text file as the user sees fit.

`public static IPreprocessor Deserialise(string data)`  
Create an instance of the `Preprocessor` from the serialsed Json string. This method is static, so can be used without instantiating the class.