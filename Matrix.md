## Matrix

Matrix holds a rectangular jagged array of data.

### Namespace

`EasyRegression.Core`

### Usage

```cs
using EasyRegression.Core;

...

// Set up some input data
double[][] data = _someRectangularJaggedArray;

// Create instance of Matrix
var matrix = new Matrix<double>(data);
```


### Properties

`public T[] this[int index] { get; set; }`  
Allows rows of the matrix to be accessed by index.

`public T[][] Data { get; }`  
Get the data instance.

`public int Length { get; }`  
Get the length of the data instance.

`public int Width { get; }`  
Get the width of the data instance.