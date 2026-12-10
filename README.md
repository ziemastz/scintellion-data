# Scintellion Data

Scintellion Data is a project for parsing and organizing the physical data
needed for activity calculations using the TDCR method.

## About TDCR

TDCR stands for **Triple-to-Double Coincidence Ratio**. It is a method used in
liquid scintillation counting to determine detection efficiency from
coincidence measurements and, with the appropriate physical data and model,
to calculate the activity of a radioactive sample.

## Project goals

The project is intended to:

- Read required physical and measurement data from different data sources and
  formats.
- Validate the input and make missing or invalid values easier to identify.
- Convert parsed data into a consistent structure for use in TDCR activity
  calculations.
- Export the parsed data as JSON and as a generic data model that records the
  model version and the source of the data.
- Keep data parsing separate from calculation logic, so additional formats
  and data types can be supported over time.

The exact supported data types and input formats will be documented as they
are implemented.

## Project status

This repository currently contains the project overview. The parsing and
calculation capabilities described above are planned and are not yet
implemented.
