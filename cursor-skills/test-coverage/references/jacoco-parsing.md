# JaCoCo XML Report Parsing

## Report Location

Default: `build/reports/jacoco/test/jacocoTestReport.xml`

Multi-module: `<module>/build/reports/jacoco/test/jacocoTestReport.xml`

## XML Structure

```xml
<report name="project">
  <package name="com/paramount/api/plutotv/sync">
    <sourcefile name="PlutoBiSyncService.java">
      <line nr="41" mi="0" ci="1" mb="0" cb="0"/>
      <line nr="42" mi="1" ci="0" mb="0" cb="0"/>
      <counter type="INSTRUCTION" missed="20" covered="180"/>
      <counter type="BRANCH" missed="4" covered="12"/>
      <counter type="LINE" missed="8" covered="72"/>
      <counter type="METHOD" missed="1" covered="15"/>
      <counter type="CLASS" missed="0" covered="1"/>
    </sourcefile>
  </package>
</report>
```

## Calculating Line Coverage

From `<counter type="LINE">`:

```
coverage_pct = covered / (covered + missed) * 100
```

Example: `covered=72, missed=8` → `72 / 80 * 100 = 90.0%`

## Finding a Specific File

Convert the Java file path to JaCoCo's format:

```
src/main/java/com/paramount/api/plutotv/sync/PlutoBiSyncService.java
→ package: com/paramount/api/plutotv/sync
→ sourcefile: PlutoBiSyncService.java
```

Search: `<package name="com/paramount/api/plutotv/sync">` → `<sourcefile name="PlutoBiSyncService.java">`

## Identifying Uncovered Lines

Each `<line>` element has:
- `nr` — line number
- `mi` — missed instructions
- `ci` — covered instructions
- `mb` — missed branches
- `cb` — covered branches

Lines with `mi > 0` and `ci == 0` are fully uncovered.
Lines with `mb > 0` have uncovered branches (partial coverage).

## Extracting via Command Line

```bash
# Quick check: parse coverage for a specific file using xmllint
xmllint --xpath '//sourcefile[@name="PlutoBiSyncService.java"]/counter[@type="LINE"]' \
  build/reports/jacoco/test/jacocoTestReport.xml

# Using grep for quick scan
grep -A1 'sourcefile name="PlutoBiSyncService.java"' \
  build/reports/jacoco/test/jacocoTestReport.xml | grep 'type="LINE"'
```

## Branch Coverage (Supplementary)

While line coverage is the primary gate (≥80%), branch coverage indicates thoroughness:

```
branch_pct = covered / (covered + missed) * 100
```

From `<counter type="BRANCH">`. Report branch coverage alongside line coverage when below 70%.
