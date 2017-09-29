### Initialization / Bootstrapping

#### Declarative 

The template is defined on the HTML page itself and data is passed to it by reference.

Here, the chart data is provided as part of the chart's config object which is referenced on the global scope:
```html
// index.html
<!-- data (section and chart both) and chart config objects available on the global scope directly referenced in the template -->
<script>
window.dvData1 = {
    title: "Hi",
    message: "This is the first DV instance and a simple chart."
};

window.dvChartConfig1 = {
      xAxis: {
        categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'
        ]
      },
      series: [{
        data: [29.9, 71.5, 106.4, 129.2, 144.0, 176.0, 135.6, 148.5, 216.4, 194.1, 95.6, 54.4],
        type: 'column'
      }]
    }
};
</script>
<script src="https://eccc.cdn.ca/dqv@1.0.0.js"></script>

<div dv-section dv-data="dvData1" id="dv1">
  <h2>{{ title }}</h2>
  <p>{{ message }}</p>
  
  <dv-chart dv-config="dvChartConfig1"></dv-chart>
</div>
```

The chart data can be referenced separately from the chart's config object:
```html
// index.html
<script>
window.dvData2 = {
    title: "Hi",
    message: "This is the first DV instance and a simple chart."
};

window.dvChartConfig2 = {
      xAxis: {
        categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'
        ]
      },
      series: [{
        // data is provided separatelly
        type: 'column'
      }]
    }
};
window.dvChartData2 = [[29.9, 71.5, 106.4, 129.2, 144.0, 176.0, 135.6, 148.5, 216.4, 194.1, 95.6, 54.4]];
</script>
<script src="https://eccc.cdn.ca/dqv@1.0.0.js"></script>

<div dv-section dv-data="dvData2" id="dv2">
  <h2>{{ title }}</h2>
  <p>{{ message }}</p>
  
  <dv-chart dv-data="dvChartData2" dv-config="dvChartConfig2"></dv-chart>
```

Template and chart config can be provided via a callback function:
```html
// index.html
<!-- the template references functions available on the global scope which return data (section and chart both) and chart config (either a plain object of a Promise) -->
<script>
window.getDVData3 = () => ({
    title: "Hi",
    message: "This is the first DV instance and a simple chart."
});

window.getDVChartConfig3 = () => ({
      xAxis: {
        categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'
        ]
      },

      series: [{
        data: [29.9, 71.5, 106.4, 129.2, 144.0, 176.0, 135.6, 148.5, 216.4, 194.1, 95.6, 54.4],
        type: 'column'
      }]
    }
  });
</script>
<script src="https://eccc.cdn.ca/dqv@1.0.0.js"></script>

<div dv-section dv-data="getDVData3()" id="dv3">
  <h2>{{ title }}</h2>
  <p>{{ message }}</p>
  
  <dv-chart dv-config="getDVChartConfig3()"></dv-chart>
</div>
```

When creating a standalone chart without a template section, there is no need to provide data object to the `dv-section`:
```html
// index.html
<script>
window.getDVChartConfig4_1 = () => ({
      xAxis: {
        categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'
        ]
      },

      series: [{
        data: [29.9, 71.5, 106.4, 129.2, 144.0, 176.0, 135.6, 148.5, 216.4, 194.1, 95.6, 54.4],
        type: 'column'
      }]
    }
  });
</script>
<script src="https://eccc.cdn.ca/dqv@1.0.0.js"></script>

<div dv-section>  
  <dv-chart dv-config="getDVChartConfig4_1()"></dv-chart>
</div>
```

Just a template, without a chart:

```html
// index.html
<script>
window.getDVData4_2 = {
    title: "Hi",
    message: "This is the first DV instance and a simple chart."
};
</script>
<script src="https://eccc.cdn.ca/dqv@1.0.0.js"></script>

<div dv-section dv-data="dvData4_2">  
  {{ title }}
  {{ message }}
</div>
```

No extra JavaScript code is required with this setup - DV Sections will be auto-bootstrapped when their respective data/configs become available.

DV Sections can be retrieved using their ids specified in the template; if no id was specified, the DQV global object exposes all available DV Sections.

```js
// index.js
DQV.getDV(id: string): DVSection
DQV.allDVs(): DVSection[]
```

#### Programmatic

The template, data and chart config can be provided using API calls. DQV exposes a single global object name `DQV` which which provides constructors for Section and Chart.

If there are several charts in a DV Template, each DV Chart needs to be created separately.

```html
// index.html
<script src="https://eccc.cdn.ca/dqv@1.0.0.js"></script>

<div id="dvMountPoint1"></div>
```

```js
// index.js
const template = `
  <div id="dv5">
    <h2>{{ title }}</h2>
    <p>{{ message }}</p>
  
    <dv-chart id="dvChart5_1"></dv-chart>
    <dv-chart id="dvChart5_2"></dv-chart>
  </div>
`;

const data = {
    title: "Hi",
    message: "This is the first DV instance and a simple chart."
};

// config object includes configs for all the charts in the DV instance
const chartConfig = {
	dvChart5_1: {
      xAxis: {
        categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']
    },

      series: [{
        data: [29.9, 71.5, 106.4, 129.2, 144.0, 176.0, 135.6, 148.5, 216.4, 194.1, 95.6, 54.4],
        type: 'column'
      }]
    },
    dvChart5_2: {...}
 };

// create DQV Charts
const dvchart1: DVChart = new DQV.Chart({ id: 'dvChart5_1', config: chartConfig.dvChart5_1 });
const dvchart2: DVChart = new DQV.Chart({ id: 'dvChart5_2', config: chartConfig.dvChart5_2 });

// create a new DV Section and pass the charts into it
const dvsection: DVTemplate = new DQV.Section({ template, data, charts: [dvchart1, dvchart2] });

// mount it to an HTML element
dvsection.mount(document.getElementById('dvMountPoint1'));
```

`data`, `template`, and `charts` can be supplied separately.
```js
const dvchart: DVChart = new DQV.Chart();
dvchart.id = id;
dvchart.config = chartConfig;

const dvSection: DVSection = new DQV.Section();
dv.data = data
dv.template = template
dv.charts = chart;
// or 
dv.charts = [chart];

dv.mount(document.getElementById('dvMountPoint1'));
```

If chart data is not supplied with the chart config, it needs to be set separately:

```js
// index.js
const template = `<div id="dv6">
  <dv-chart id="dvChart6"></dv-chart>
</div>`;

const chartConfig = {
      xAxis: {
        categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'
        ]
      },

      series: [{
        // data provided separately
        type: 'column'
      }]
 };
  
const chartData = [[29.9, 71.5, 106.4, 129.2, 144.0, 176.0, 135.6, 148.5, 216.4, 194.1, 95.6, 54.4]];

const dvchart: DVChart = new DQV.Chart({ id: 'dvChart6', config: chartConfig });
dvchart.data = chartData;
// or 
const dvchart: DVChart = new DQV.Chart({ id: 'dvChart6', config: chartConfig, data: chartData });

const dv: DVSection = new DQV.Section();
dv.template = template
dv.charts = dvchart;

```

Even an empty DV Section can be mounted, but it will be rendered, well, empty.

```js
// index.js
// default template = ""
// default data = {}
// default charts = []
const dv: DVSection = new DQV.Section();

dv.mount(document.getElementById('dvMountPoint1'));
```

Setting `data()`, `template()` ,or `charts` after the DV Section is mounted, will re-compile and re-mount the instance.

It's possible to change data belonging to the template inline, without setting `data` on the section, but that won't work for charts.

```js
// index.js
const data = {
    title: "Hi",
    message: "This is the first DV instance and a simple chart."
};

const dv: DVSection = new DQV({ data, template, charts });
data.title = 'Hi, there!'
```

#### Hybrid
Templates are defined on the HTML page, but data and chart configs are supplied using API calls.

```html
// index.html
<script src="https://eccc.cdn.ca/dqv@1.0.0.js"></script>

<div dv-section id="dv8">
  <h2>{{ title }}</h2>
  <p>{{ message }}</p>
  
  <dv-chart id="dvChart8"></dv-chart>
</div>
```

```js
// index.js
const data = {
    title: "Hi",
    message: "This is the first DV instance and a simple chart."
};

// config object includes configs for all the charts in the DV instance
const chartConfig = {
	  xAxis: {
        categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
          'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'
        ]
      },

      series: [{
        // data is supplied separately
        type: 'column'
      }]
  };

const chartData = [[29.9, 71.5, 106.4, 129.2, 144.0, 176.0, 135.6, 148.5, 216.4, 194.1, 95.6, 54.4]];

// a DV instances will not auto-mount when declared on the page without proper data or charts provided

const dvchart: DVChart = new DQV.Chart({ id: 'dvChart8', config: chartConfig, data: chartData });

const dvsection = DQV.sections['dv8'];
dv.data = data;
dv.charts = dvchart;

// a DV instance will auto-mount when all four components are provided (data, template, chartConfig, and chartData).
```

### API and Markup

#### Declarative

##### dv-section

Marks the root node of a DV Section. Each DV Section must be marked with `dv-section`. Nesting DV Sections is not allowed.

```html
// index.html
<div dv-section>
  {{ message }}
</div>
```

##### id: string

Used to retrieve a DV Section using an API call.

```html
// index.html
<div dv-section id="dv1">
  {{ message }}
</div>
```

```js
// index.js
const dv = DQV.sections['dv1'];
```

##### dv-data: string

Points to the data source (object or function) for the DV instance on the global scope.

```html
// index.html
<div dv-section dv-data='dataOjbect'>
  {{ message }}
</div>
```

##### [dv-chart] id: string

Used to set chart's config and data object; the Highcharts reference can be retreived using an API call.

```html
// index.html
<div dv-section id="dv2">
  <dv-chart dv-chart-id="chart2"></dv-chart>
</div>
```

```js
// index.js
const dvsection = DQV.sections['dv2'];
const chart: DVChart = dvsection.charts['chart2'];
const highchart = chart.highchart; // returns an instance of Highcharts chart
```

##### [dv-chart] dv-config: string

Points to the data source (object or function) for the DV Chart on the global scope. It's possible to provide chart data in the config object.

```html
// index.html
<div dv-section>
  <dv-chart dv-config="configObject"></dv-chart>
</div>
```

##### [dv-chart] dv-data: string

Points to the data source (object or function) for the DV Chart on the global scope. A chart config must be provided separately when using `dv-data`.

```html
// index.html
<div dv-section>
  <dv-chart dv-config="configObject" dv-data="dataObject"></dv-chart>
</div>
```

#### Programmatic

##### DQV.Section

###### constructor({ id: string, template: string, data: object | () => object | Promise<object>, charts: DVChart |DVChart[] })

Creates a new instance of DV Section; takes a single optional argument in the form of:

```json
id: string, // generated or pulled from the declarative template if not provided
template: string, // valid HTML string
data: object, // free form object to provide data to the template,
charts: DVChart | DVChart[]
```

```js
// index.js
const dv: DVSection = new DQV.Section({ template, data, charts });
```

###### template: string

Sets the section's template, re-compiles, and re-mounts it:

```js
// index.js
const dv: DVSection = new DQV.Section({ ... });
dv.template = newTemplate;
```

###### data: object | () => object | Promise<object>

Sets the section's data, re-compiles, and re-mounts it:

```js
// index.js
const dv: DVSection = new DQV.Section({ ... });
dv.data = newData;
```

###### charts: DVChart | DVChart[]

Sets charts that are referenced by the section's template (it's possible to provide chart data in its config), re-compiles, and re-mounts it:

```js
// index.js
const dv: DVSection = new DQV.Section({ ... });
dv.charts = charts;
```

Can be used to retrieve an instance of DV Chart:

```js
// index.js
const dvchart = dv.charts['dvchartid'];
```

###### mount(element: HTMLelement)

Called against a DV Section. Compiles and mounts this section inside the element provided:

```js
// index.js
const dv: DVSection = new DQV.Section({ ... });
dv.mount(element);
```

Calling on already mounted instance will remove the existing instance, re-compile, and re-mount inside the new target.

##### DVChart

###### constructor({ id: string, config: object, data: object })

Creates a new instance of DV Chart; takes a single optional argument in the form of:

```json
id: string, // must be provided and match id on one of the <dv-chart> nodes in the template
config: object,
data: object
```

```js
// index.js
const dv: DVChart = new DQV.Chart({ id, config, data });
```

###### config: object | () => object | Promise<object>

Called against a DV Chart. Sets chart config optionally including chart data.

Each chart data object is an array of data arrays, one for each series of the chart.

```js
// index.js
const newConfig = {
  ...,
  series: [{
         data: [1,2,3,4],
         type: 'column'
      },
      {
         data: [5,6,7,8],
         type: 'line'
      }]
};

const dvchart: DVChart = new DQV.Chart();
dvchart.config = newConfig;

const dv: DVSection = new DQV.Section({ ... });
dv.charts = dvchart;
```

This call will re-compile and re-mount the DV Section.

###### data: object | () => object | Promise<object>

Called against a DV Chart. Sets chart data. Chart must have config and data to be mounted properly

```js
// index.js
const newConfig = {...};

const newData = {
  chart1: [
    [1,2,3,4],
    [5,6,7,8]
  ]
};

const dvchart: DVChart = new DQV.Chart({ config: newConfig });
dvchart.data = newData;

const dv: DVSection = new DQV.Section({ ... });
dv.charts = dvchart;
```

This call will re-compile and re-mount the DV Section.

###### highchart: Highcharts

Returns a Highcharts reference.

```js
// index.js
const dvsection = DQV.sections['dv2'];
const chart: DVChart = dvsection.charts['chart2'];
const highchart = chart.highchart; // returns an instance of Highcharts chart
```