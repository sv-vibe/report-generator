# Stage related outputs beside their destinations

Report pairs and sidecar sets can fail after individual files have been rendered. On supported POSIX hosts, staged_outputs prepares independent files beside their destinations and coordinates publication with directory locks. Path checks protect inputs, aliased destinations and existing reports. Overwrite requires explicit opt-in.

Replacement is atomic per file. A concurrent reader can see a partially published set. On an exception the publisher attempts rollback. After process termination, retrying the original ordered paths can recover an incomplete creation only when the staged links and digests establish ownership. These limits also apply when callers finish annotations in scratch before publishing both reports.

[Publication and recovery](../../report_generator/v2/_outputs.py) · [Paired reports](../../report_generator/v2/reports.py) · [Output failure and retry tests](../../tests/test_v2_evaluation_reports.py) · [Public API](../plans/shared-extraction/api.md)
