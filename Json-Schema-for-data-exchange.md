# Json schema for data exchange
Here is json schema for the data exchange from host app to the ReportBuilder component.

Incoming data can have multiple datasets. It is an array of datasets. A single dataset can include following properties:
* id
* name
* chartType
* layout
* data

_chartType_ can be "line", "bar", "pie", "scatter", "table"

_layout_ defines the attributes of the view

_data_ contains the actual raw values

```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "http://videostation.us/reportbuilder/report-input.json",
  "description": "JSON schema for report builder data input",
  "type": "object",
  "definitions": {
    "chartType": {
      "type": "string",
      "enum": ["line", "bar", "pie", "scatter", "table"]
    },
    "data_array": {
      "description": "An {array} of data. The value MUST be an {array}, or we ignore it. Note that typed arrays (e.g. Float32Array) are supported",
      "type": "array"
    },
    "boolean": {
      "description": "A boolean (true/false) value.",
      "type": "boolean"
    },
    "number": {
      "description": "A number or a numeric value (e.g. a number inside a string).",
      "type": "number"
    },
    "string": {
      "description": "A string value. Numbers are converted to strings",
      "type": "string"
    },
    "color": {
      "description": "A string describing color. Supported formats: - hex (e.g. '#d3d3d3') - rgb (e.g. 'rgb(255, 0, 0)') - rgba (e.g. 'rgb(255, 0, 0, 0.5)') - hsl (e.g. 'hsl(0, 100%, 50%)') - hsv (e.g. 'hsv(0, 100%, 100%)') - named colors (full list: http://www.w3.org/TR/css3-color/#svg-color)",
      "type": "string"
    },
    "font": {
      "type": "object",
      "properties": {
        "family": {
          "description": "HTML font family - the typeface that will be applied by the web browser. The web browser will only be able to apply a font if it is available on the system which it operates. Provide multiple font families, separated by commas, to indicate the preference in which to apply fonts if they aren't available on the system.",
          "$ref": "#/definitions/string"
        },
        "size": {
          "$ref": "#/definitions/number"
        },
        "color": {
          "$ref": "#/definitions/color"
        }
      }
    },
    "orientation": {
      "enum": ["v", "h"]
    }
  },
  "properties": {
    "id": {
      "description": "Unique identifier",
      "$ref": "#/definitions/string"
    },
    "name": {
      "description": "Readable name",
      "$ref": "#/definitions/string"
    },
    "chartType": {
      "description": "Chart type",
      "$ref": "#/definitions/chartType"
    },
    "layout": {
      "type": "object",
      "properties": {
        "title": {
          "type": "object",
          "properties": {
            "text": {
              "$ref": "#/definitions/string"
            },
            "font": {
              "$ref": "#/definitions/font"
            }
          },
          "required": ["text"]
        },
        "x-axis": {
          "type": "object",
          "properties": {
            "title": {
              "type": "object",
              "properties": {
                "text": {
                  "$ref": "#/definitions/string"
                },
                "font": {
                  "$ref": "#/definitions/font"
                }
              },
              "required": ["text"]
            }
          }
        },
        "y-axis": {
          "type": "object",
          "properties": {
            "title": {
              "type": "object",
              "properties": {
                "text": {
                  "$ref": "#/definitions/string"
                },
                "font": {
                  "$ref": "#/definitions/font"
                }
              },
              "required": ["text"]
            }
          }
        },
        "legend": {
          "type": "object",
          "properties": {
            "title": {
              "type": "object",
              "properties": {
                "text": {
                  "$ref": "#/definitions/string"
                },
                "font": {
                  "$ref": "#/definitions/font"
                }
              },
              "required": ["text"]
            },
            "orientation": {
              "$ref": "#/definitions/orientation"
            }
          }
        },
		"show-legend": {
			"$ref": "#/definitions/boolean"
		}
      }
    },
    "data": {
      "type": "array",
      "properties": {
        "x": {
          "$ref": "#/definitions/data_array"
        },
        "y": {
          "$ref": "#/definitions/data_array"
        },
        "z": {
          "$ref": "#/definitions/data_array"
        },
        "header": {
          "$ref": "#/definitions/data_array"
        },
        "cells": {
          "$ref": "#/definitions/data_array"
        },
        "labels": {
          "$ref": "#/definitions/data_array"
        },
        "values": {
          "$ref": "#/definitions/data_array"
        }
      }
    }
  }
}
```

# Sample dataset
This sample includes data for one line chart, one pie chart, and one table.
```
{
    "data": [
      {
        "id": "9e2f5152-9735-40cc-b437-bb14ebb152b6",
        "name": "Line Chart #1",
        "chartType": "line",
        "layout": {
          "title": {
            "text": "Line Chart #1 from JSON",
            "font": {
              "family": "Nunito, sans-serif",
              "size": 22,
              "color": "#000000"
            }
          },
          "x-axis": {
            "title": {
              "text": "x-axis",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            }
          },
          "y-axis": {
            "title": {
              "text": "y-axis",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            }
          },
          "legend": {
            "title": {
              "text": "",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            },
            "orientation": "h"
          },
          "show-legend": true
        },
        "data": [
          {
            "x": [10, 11, 12],
            "y": [1, 2, 3]
          }
        ]
      },
      {
        "id": "9e2f5152-9735-40cc-b437-bb14ebb152bf",
        "name": "Line Chart #2",
        "chartType": "line",
        "layout": {
          "title": {
            "text": "Line Chart #2 from JSON",
            "font": {
              "family": "Nunito, sans-serif",
              "size": 22,
              "color": "#000000"
            }
          },
          "x-axis": {
            "title": {
              "text": "x-axis",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            }
          },
          "y-axis": {
            "title": {
              "text": "y-axis",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            }
          },
          "legend": {
            "title": {
              "text": "",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            },
            "orientation": "h"
          },
          "show-legend": true
        },
        "data": [
          {
            "x": [10, 11, 12],
            "y": [1, 2, 3]
          }
        ]
      },
      {
        "id": "44a4a8b3-923a-4cdc-bb7a-5b7dc928ee2a",
        "name": "Pie Chart",
        "chartType": "pie",
        "layout": {
          "title": {
            "text": "Pie Chart",
            "font": {
              "family": "Nunito, sans-serif",
              "size": 22,
              "color": "#000000"
            }
          },
          "legend": {
            "title": {
              "text": "",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            },
            "orientation": "h"
          },
          "show-legend": true
        },
        "data": [
          {
            "values": [19, 26, 55],
            "labels": ["Residential", "Non-Residential", "Utility"]
          }
        ]
      },
      {
        "id": "44a4a8b3-923a-4cdc-bb7a-5b7dc938ee2a",
        "name": "Bar Chart",
        "chartType": "bar",
        "layout": {
          "title": {
            "text": "Bar Chart from JSON",
            "font": {
              "family": "Nunito, sans-serif",
              "size": 22,
              "color": "#000000"
            }
          },
          "x-axis": {
            "title": {
              "text": "x-axis",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            }
          },
          "y-axis": {
            "title": {
              "text": "y-axis",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            }
          },
          "legend": {
            "title": {
              "text": "",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            },
            "orientation": "h"
          },
          "show-legend": true
        },
        "data": [
          {
            x: [1, 2, 3, 4],
            y: [0.1, 0.2, 0.3, 0.4]
          }
        ]
      },
      {
        "id": "44a4a8b3-823a-4cdc-bb7a-5b7dc938ee2a",
        "name": "Scatter Chart",
        "chartType": "scatter",
        "layout": {
          "title": {
            "text": "Scatter Plot from JSON",
            "font": {
              "family": "Nunito, sans-serif",
              "size": 22,
              "color": "#000000"
            }
          },
          "x-axis": {
            "title": {
              "text": "x-axis",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            }
          },
          "y-axis": {
            "title": {
              "text": "y-axis",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            }
          },
          "legend": {
            "title": {
              "text": "",
              "font": {
                "family": "Nunito, sans-serif",
                "size": 12,
                "color": "#000000"
              }
            },
            "orientation": "h"
          },
          "show-legend": true
        },
        "data": [
          {
            "x": [
              -0.035009176998448244,
              -0.00004715754952683282,
              -0.052217644366348626,
              0.21241284430540597,
              0.08843449119441926,
              0.041178170071863085,
              -0.08340204961540937,
              -0.22738661156926204,
              -0.1562401008896202,
              0.16508690676677773,
              0.0193043163345743,
              0.07288543290252725,
              -0.11596078469394433,
              -0.011428716793018212,
              -0.08005736042757033
            ],
            "y": [
              0.1096245356788923,
              0.11337867713068428,
              -0.10859819392542414,
              0.0013541865384308904,
              0.032461412927110245,
              0.20097654131703235,
              0.1153700800941122,
              0.10828480562381271,
              -0.1619096385777119,
              0.09364494416908242,
              -0.1743932576715303,
              0.12484169836172265,
              -0.020378664530781687,
              0.12174061090577593,
              0.11079523620641962
            ],
          }
        ]
      },
      {
        "id": "3818bffc-e486-4910-828e-557b8b51c438",
        "name": "Table",
        "chartType": "table",
        "layout": {
          "title": {
            "text": "Table",
            "font": {
              "family": "Nunito, sans-serif",
              "size": 12,
              "color": "#000000"
            }
          }
        },
        "data": [
          {
            "header": ["Residential", "Non-Residential", "Utility"],
            "cells": [
              {
                "Residential": "11",
                "Non-Residential": "12",
                "Utility": "13"
              }
            ]
          }
        ]
      }
    ]
  }
```