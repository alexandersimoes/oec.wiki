# YD (Year - Destination)

## Database Columns <sup>*</sup>

<sup>*</sup> _primary keys in bold_

Column ID | Description
--- | --- 
**`year`** | **Year**
**`dest_id`** | **[Destination (country) ID](https://github.com/alexandersimoes/oec/wiki/Attributes#countries)**
`export_val` | Nominal value of exports
`import_val` | Nominal value of imports
`export_val_growth_pct` | Percentage growth of export_val over past year
`export_val_growth_pct_5` | Percentage growth of export_val over past 5 years
`export_val_growth_val` | Value change of export_val over past year
`export_val_growth_val_5` | Value change of export_val over past 5 years
`import_val_growth_pct` | Percentage growth of import_val over past year
`import_val_growth_pct_5` | Percentage growth of import_val over past 5 years
`import_val_growth_val` | Value change of import_val over past year
`import_val_growth_val_5` | Value change of import_val over past 5 years

## Sample Rows

| year | dest_id | export_val     | import_val     | export_val_growth_pct | export_val_growth_pct_5 | export_val_growth_val | export_val_growth_val_5 | import_val_growth_pct | import_val_growth_pct_5 | import_val_growth_val | import_val_growth_val_5 |
|------|---------|----------------|----------------|-----------------------|-------------------------|-----------------------|-------------------------|-----------------------|-------------------------|-----------------------|-------------------------|
| 2014 | afago   | 25942263641.00 | 54618425459.00 | 0.177                 | 0.087                   | 3898358399.00         | 8821595812.00           | -0.088                | 0.098                   | -5290508266.60        | 20472455360.00          |
| 2014 | afbdi   | 733618724.25   | 148194879.29   | 0.942                 | 0.08                    | 355794411.25          | 234153723.51            | 0.894                 | 0.019                   | 69953290.26           | 13415211.79             |
| 2014 | afben   | 6782685338.93  | 2229203230.50  | -0.039                | 0.119                   | -276980698.79         | 2921379223.50           | 1.505                 | 0.305                   | 1339368866.05         | 1640640974.10           |
| 2014 | afbfa   | 3578276475.77  | 3622203541.17  | -0.166                | 0.112                   | -712523573.83         | 1469552685.56           | 0.333                 | 0.284                   | 905564868.14          | 2585982395.05           |
| 2014 | afcaf   | 399528770.96   | 72272894.46    | -0.037                | 0.05                    | -15495986.46          | 85962193.76             | -0.358                | -0.067                  | -40227485.26          | -30191757.47            |