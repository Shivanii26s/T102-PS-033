Decision Log

Project: Warehouse Putaway and Picking Engine with FIFO/FEFO and Bin Capacity

Team ID: T102
Problem Statement: PS-033
Section: ISE D

Team Members

1. SHIVANI S – 1AT24IS179
2. SHIVASHANKARA B – 1AT24IS180

⸻

1. Technology Selection

Decision: Python 3.10 or later was selected for implementation.

Reason: Python provides a straightforward way to implement the warehouse operations, business rules, CSV processing and automated testing.

2. Input and Output Format

Decision: CSV files and a pipe-delimited command file were selected for input and processing. CSV files are also used for generated reports.

Reason: This supports the command-file-driven project requirements and makes the input and output data easy to inspect.

3. Application Architecture

Decision: The application was divided into separate service modules, with a central command-line application coordinating them.

Reason: Modular development makes the code easier to maintain, test and integrate.

4. Inventory Management

Decision: Inventory is tracked using bin ID, SKU ID and lot number.

Reason: This allows the system to track different stock lots independently, including when the same lot is stored in different bins.

5. Putaway and Bin Capacity

Decision: Putaway follows a defined bin-selection priority:

* Existing bin containing the same SKU and lot.
* Empty bin in the SKU’s home zone.
* Another empty temperature-compatible bin.

Unit capacity and weight capacity are checked before placing stock.

Reason: This helps use warehouse space efficiently while preventing incompatible or over-capacity storage.

6. FIFO and FEFO

Decision: FIFO is used for non-expiry-tracked stock, while FEFO is used for expiry-tracked stock.

Reason: FIFO prioritises older received stock, while FEFO prioritises stock with the earliest expiry date.

7. Reservation Management

Decision: Stock reservations are maintained separately from physical inventory quantities. Reservations expire after 48 hours unless confirmed.

Reason: This prevents multiple orders from reserving the same available stock.

8. Picking Sequence

Decision: A serpentine picking sequence is used, with alternating UP and DOWN bin directions across aisles.

Reason: This provides an organised picking route through the warehouse.

9. Replenishment

Decision: Replenishment is triggered when pick-face stock falls below 20% of its unit capacity. The system attempts to replenish it towards 80%, subject to available stock and capacity.

Reason: This helps maintain stock availability in pick-face bins.

10. Expiry and Quarantine

Decision: Expiry-tracked stock with seven or fewer days remaining is blocked from picking. Eligible stock is moved to quarantine during end-of-day processing.

Reason: This prevents near-expiry stock from being selected for customer orders.

11. Cycle Counting and Audit

Decision: Cycle-count variances are checked against a defined threshold. Bins with variances exceeding the threshold are frozen until adjustment.

Reason: This helps identify stock discrepancies and maintain inventory accuracy.

12. Testing Strategy

Decision: Pytest was selected for automated testing of individual services and application-level operations.

Reason: Automated tests help verify business rules, input validation, inventory operations and generated output files.

13. Data Storage

Decision: The application maintains working inventory and command state in memory during a run. CSV files are used for input and reporting.

Reason: This keeps the implementation aligned with the command-line project design without requiring a database.

14. Version Control and Team Integration

Decision: GitHub was selected to maintain the project repository and combine the work of both team members.

Reason: It provides a shared location for source code, documentation, testing and project updates.

⸻

Conclusion

The team selected a modular Python-based command-line architecture with CSV input/output, inventory validation, FIFO/FEFO stock selection, reservations, picking, replenishment, expiry management and cycle counting. These decisions were made to support the requirements of the Warehouse Putaway and Picking Engine while keeping the implementation organised, testable and maintainable.