# Loading data into the visualiser

Loading data into the visualiser is essential to make use of the application. This article describes the data format used by the visualiser, how to get data out of the CMSSW framework and the different ways in which data can be loaded into the application.

## Data format

The visualiser uses a JSON formatted ASCII text file to describe the event data and its components. The use of JSON allows to add structure to the data which in turn allow to relate the different data elements. The current implementation of the format also supports multiple events stored in a list, each in a separate *event* object.

There are three types of data elements described in the file describing:

- stubs
- fitted particle candidates (candidates)
- true (tracking) particles (TP's)

### Hierarchy structure

The data elements are structured in the following way:

- events list
  + candidates list
    * candidate data
        - coordinates
        - kinematic parameters (p_t, etc.)
    * candidate stubs
        - coordinates
        - descriptive parameters
    * candidate tp
        - coordinates
        - kinematic parameters(p_t, etc.)

### JSON sample

Above structure roughly traslates to the following JSON code

    {
        "events": [
            {
                "candidates": [
                    {
                        "pt": <value>,
                        "phi0": <value>,
                        "q": <value>,
                        "eta": <value>,
                        "theta": <value>,
                        "chi2dof": <value>,
                        "eta_reg": <value>,
                        "phi_sec": <value>,
                        "coords": [[x1,y1,z1], ... , [xn, yn, zn]],
                        
                        "stubs":[
                            "coords": [x,y,z],
                            "genuine": true/false
                        ],
                            
                        "tp": {
                            "pt": <value>,
                            "phi0": <value>,
                            "q": <value>,
                            "m": <value>,
                            "eta": <value>,
                            "theta": <value>,
                            "coords": [[x1,y1,z1], ... , [xn, yn, zn]]
                        }
                    }
                ]
            },
            ...
        ]
    }

where the top level object also hold descriptive information about the data file itself, such as when the file was generated, the size of the sample, type of events included, etc.

### Generating trajectories


    
## Exporting data from CMSSW


## Working with local data files


## Working with remote data files


