<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=170&color=0:111827,55:164e63,100:0f766e&text=LogSentry&fontColor=ffffff&fontSize=38&fontAlignY=42&desc=Project%20Overview%20%7C%20Prakash%20Chakali&descAlignY=67&descSize=14" width="100%" alt="LogSentry banner"/>

[![Stars](https://img.shields.io/github/stars/Chakaliprakash/LogSentry?style=flat-square)](https://github.com/Chakaliprakash/LogSentry/stargazers) [![Forks](https://img.shields.io/github/forks/Chakaliprakash/LogSentry?style=flat-square)](https://github.com/Chakaliprakash/LogSentry/forks) [![Last Commit](https://img.shields.io/github/last-commit/Chakaliprakash/LogSentry?style=flat-square)](https://github.com/Chakaliprakash/LogSentry/commits)

# LogSentry

<p><em>A Core Java multithreaded log analyzer for parallel search, filtering, and structured log summaries.</em></p>

[Repository](https://github.com/Chakaliprakash/LogSentry) · [Issues](https://github.com/Chakaliprakash/LogSentry/issues) · [Developer portfolio](https://prakash-chakali-portfolio.vercel.app/)

<sub>Prakash Chakali · Project documentation</sub>

</div>

---

## Features

- Search log entries by keyword.
- Filter by log level such as `INFO`, `WARN`, `ERROR`, and `DEBUG`.
- Search by error code.
- Summarize log-level and error-code counts.
- Compare single-threaded and multithreaded processing.
- Generate sample log data for testing.

## Technology

- Java 17
- Maven
- `ExecutorService`, `Future`, and concurrent result aggregation

## Build

```bash
mvn package
```

## Run

Start the interactive console:

```bash
java -jar target/logsentry-1.0.0.jar
```

To run a benchmark against a log file:

```bash
java -jar target/logsentry-1.0.0.jar --benchmark sample_logs.log 4 ERROR
```

The benchmark arguments are the file path, thread count, and search query. Generate a sample file from the interactive menu if one is not present.

## Author

[Prakash Chakali](https://github.com/Chakaliprakash)

