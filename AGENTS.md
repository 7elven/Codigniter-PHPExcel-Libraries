# Repository guidance

## Keep intact

Keep application changes in `libraries/` when possible; `third_party/` is vendored PHPExcel. Preserve the workbook conversion contract for header, values and configured date columns.

## Verify changes

Run `php -l` on changed PHP files. For conversion changes use a small synthetic XLSX with a header, one data row and a date, and check the output structure against the README contract.

## Finish the task

State the intended result, scope and acceptance check before changing behavior. Use the smallest diff that satisfies the check. If one approach is blocked, try an in-scope alternative and report exactly what remains unverified. Use long runs only with a measurable finish line and a time limit.
