# How to Bind Array Collection Values in Syncfusion Blazor Chart

## Overview

This sample demonstrates how to display array-based data in a Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts) component. The implementation uses a model that contains a `double[]` array and exposes a calculated property that returns a specific indexed value from that array.

This approach is useful when application data is stored in arrays or collections but chart series require a single numeric field for binding. The sample maps the calculated property to the chart series so that array elements can be rendered as chart points without restructuring the original data source.

## Features

- **Array collection data binding** - Demonstrates how to bind array-based data collections directly to a Blazor Chart.
- **Simple data source integration** - Uses arrays as the chart data source for quick and efficient chart population.
- **Dynamic data visualization** - Renders chart series dynamically based on values provided in array collections.
- **Category and value mapping** - Maps array data to chart axes for accurate data representation and visualization.
- **Multiple data point support** - Displays and analyzes multiple records from array-based datasets within a single chart.
- **Flexible data binding approach** - Demonstrates an alternative to complex models by using lightweight array collections.
- **Efficient Chart rendering** - Simplifies chart configuration while maintaining rich visualization capabilities.
- **Customizable Chart appearance** - Supports configuring axes, legends, titles, tooltips, and data labels alongside array-bound data.
- **Syncfusion Chart integration** - Showcases data binding capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`BlazorApp1.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `BlazorApp1.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

**Home.razor**:

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart  Title="Inflation - Consumer Price">

    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category">
        </ChartPrimaryXAxis>
    <ChartSeriesCollection>
        <ChartSeries DataSource="@ConsumerDetails" XName="X" YName="YValue" Type="ChartSeriesType.Column"></ChartSeries>
    </ChartSeriesCollection>

</SfChart>

@code {    

    public class ChartData
    {   
        public string X { get; set; }        
        public double[] Y { get; set; }
        public double YValue { get { return Y[0] ; } }

    }

    public List<ChartData> ConsumerDetails = new List<ChartData>    
    {
        new ChartData { X= "USA",  Y = new double[]{4,10} },
        new ChartData { X= "GBR",  Y = new double[]{10,10} },
        new ChartData { X= "CHN",  Y = new double[]{5,10} },
        new ChartData { X= "UK",   Y = new double[]{4,10} },
        new ChartData { X= "AUS",  Y = new double[]{6,10} },
        new ChartData { X= "IND",  Y = new double[]{4,10} },
        new ChartData { X= "DEN",  Y = new double[]{8,10} },
        new ChartData { X= "MEX",  Y = new double[]{9,10} }
    };    
}

```

The following screenshot illustrate the output of the above code snippet.

**Output:**

![Array value in Blazor chart](array-value-in-chart.png)

## Conclusion

We hope you enjoyed learning how to bind value from array collection in Blazor Chart component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://blazor.syncfusion.com/documentation/chart/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=bootstrap5) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/teamlicense) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/create), or [feedback portal](https://www.syncfusion.com/feedback/blazor-components?control=charts). We are always happy to assist you!