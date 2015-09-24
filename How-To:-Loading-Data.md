# Loading data into the visualiser

Loading data into the visualiser is essential to make use of the application. This article describes the data format used by the visualiser, how to get data out of the CMSSW framework and the different ways in which data can be loaded into the application.

## Data format

The visualiser uses a JSON formatted ASCII text file to describe the event data and its components. The use of JSON allows to add structure to the data which in turn allow to relate the different data elements. There are three types of data elements described in the file describing:

- stubs
- fitted particle candidates (candidates)
- true (tracking) particles (TP's)

The current implementation of the format also supports multiple events stored in a list, each 


- events list
  + candidates list
    = candidate data
        - coordinates
        - kinematic parameters (p_t, etc.)
    = candidate stubs
        - coordinates
        - descriptive parameters
    = candidate tp
        - coordinates
        - kinematic parameters(p_t, etc.)
    

    {
        "events": [
            {
                "candidates": []
            }
        ]
    }

## Exporting data from CMSSW


## Working with local data files


## Working with remote data files


