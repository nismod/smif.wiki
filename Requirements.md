# Requirements

## NismodDB++

### Datafile Interface

Smif is using the DataInterface to access project configurations (units, region_sets etc), system-of-systems, sector - model configurations (inputs, outputs, dependencies, timesteps etc.) and data. This list of methods is inherited by DatafileInterface and DatabaseInterface. The DatafileInterface is fully implemented and currently in use by Nismod2. The DatabaseInterface is not implemented and returns NotImplemented expections when this is attempted.

The requirement is to implement the methods in DatabaseInterface so that this satisfies the interface defined by the DataInterface and return data in the same format as the DatafileInterface does, which are typically dicts or list of dicts - directly parsed from the yaml configuration files, which you can find in the smif documentation. The __init__ method may contain specific arguments required to configure the database connection.