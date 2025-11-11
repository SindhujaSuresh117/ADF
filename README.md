Azure Data Factory (ADF) is Microsoft’s cloud-based data integration and ETL (Extract, Transform, Load) service. It allows you to create, schedule, and orchestrate data workflows (pipelines) that move and transform data across various sources — both on-premises and in the cloud.

# The 1st image shows a complete ADF pipeline with several connected activities

Copy data2: Copies data from a source dataset.

Get Metadata1: Retrieves metadata (like file structure or last modified date) from the copied data.

ForEach1: Iterates through metadata results; inside it, an activity (If file matches) performs a conditional check for each item.

Data flow1: Executes a data flow transformation after the loop.

# Pipeline Status:

All activities — Copy data2, Get Metadata1, ForEach1, and Data flow1 — show “Succeeded”, meaning the entire workflow ran successfully.

The Integration Runtime used includes:

AutoResolveIntegrationRuntime (East US) for Copy and Metadata.


# The 2nd image Data Flow (dataflow1)

source1: Reads the input dataset.

select1: Selects specific columns for processing.

filter1: Applies a filter condition to remove unwanted rows.

visa / mastercard / otherthanvisa: Splits data into multiple streams based on card type.

aggregate1: Performs aggregation operations (like sum/count) on filtered data.

sink1: Writes the final output to a DelimitedText (CSV-like) destination.

# Purpose:
The Data Flow extracts, filters, classifies (by card type), aggregates, and then exports data into a text file output.
