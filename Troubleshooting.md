If MicrobeTrace isn't doing what you expect, these steps usually find the answer.

1. **Old or broken version?** See [Troubleshooting - Caching](Troubleshooting---Caching).
2. **Data not loading as expected?** Check each file's kind and column choices in the Files view; see [Loading Files](Loading-Files). Where files disagree about a node, the [Conflicts](Conflicts) view lists the differences.
3. **A view is empty?** Each view says what data it needs when it opens. Maps need location columns; Timeline and Gantt need a column of dates.
4. **The network looks wrong?** See [Suspicious Network Topologies](Suspicious-Network-Topologies) and [Thresholds and Clusters](Thresholds-and-Clusters). Strange genetic distances often come from a poor [alignment](Alignment).
5. **Still stuck?** Search the [existing issues](https://github.com/aaboyles/MicrobeTrace/issues?q=is%3Aissue), and if nobody has reported it, [open a new one](https://github.com/aaboyles/MicrobeTrace/issues/new).

## Reporting a problem

A good report says what you did, what you expected, and what happened instead. Include your browser and its version, the MicrobeTrace version (Help > About), and a screenshot of any error.

If your problem depends on particular data, make a small file that shows it with made-up IDs and values.

**Never post personally identifiable or patient data in an issue.** GitHub issues are public.

To see developer messages in your browser's console, open MicrobeTrace with `?debug` at the end of the address.
