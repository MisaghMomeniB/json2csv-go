# JSON to CSV Converter in Go

A standalone Go utility that converts a JSON array of objects into a CSV file.

## Requirements

Go; standard library only.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/json2csv-go.git
cd json2csv-go
# Create input.json in the repository root, then:
go run src/main.go
```

## Features and usage

Example input: [{"name":"Alex","score":10},{"name":"Sam","score":20}]. The program selects the first matching *.json file in the working directory and writes a CSV with the same base name. Headers come from the first record; missing fields become empty cells.

## Project structure

src/main.go — file discovery, decoding and CSV writing.

## Limitations and development notes

Header order is not guaranteed because Go map iteration is unordered. Fields absent from the first object are omitted, nested data is not flattened, and existing CSV output can be overwritten. Use a single input file and trusted data; spreadsheet formula injection is not sanitized.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.
