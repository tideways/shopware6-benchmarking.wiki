Running and generation of the report is separated into two different commands, because they might be run on different machines and some time has to pass after the test has run until Tideways has processed the last data. You should run the `generate-report` command 2-5 minutes after the benchmark completed.

```
php bin/sw-bench generate-report -c myprofile.json
```

If you don't have `wkhtmltopdf` installed or want to skip the generation of the PDF, pass the `--skip-pdf` or `-p` flag to the command.

The output of the command will link you the path to the generated HTML and PDF. Depending on your terminal version you can click on them to open.