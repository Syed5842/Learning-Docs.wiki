****1. Conditional Split****

****2. Exists****

****3. Union****

****4. Joins****
* LEFT Outer Join - Left table all data + Matched records
* Right Outer Join - Right table all data + Matched records
* Full Outer Join - All records
* Inner Join - Only matched records
* Custom Join (Cross Join)

**5. Aggregate (As GroupBy clause in SQL)**
* Sum
* Min
* Max
* Count

**6. Surrogate Key**
* Unique Identification:- Surrogate keys serve as unique identifiers for each record in a database.
* Use the surrogate key transformation to add an incrementing key value in each row of data. This is useful when creating dimension tables in star schema analytical data model.
* In a star schema, each member in your dimension tables require a unique key that is non-business key

**7. Select**
* Use the select transformation to rename, drop or reorder columns.
* This transformation does not alter row data but choose which columns are propagated downstream.

**8. Lookup**
* A lookup transformation is similar to left outer join.
* All rows from primary stream will exist in the output steam with additional columns from the lookup stream.

**9. Derived Columns**
* Use the derived column transformation to generate new columns into data flow or to modify existing fields.

**10. Pivot**
* Use the pivot transformation to create multiple columns from the unique row value of a single column.
* Pivot is an aggregate transformation where we select group by columns and generates pivot columns using aggregate functions.

**11. Unpivot**
* Use Unpivot in a mapping data flow as a way to turn an unnormalized dataset into a more normalized version by expanding values from multiple columns in a single record or multiple records with the same values in a single column. 

**12. Rank**
* Use the Rank transformation to generate an ordered ranking based upon sort conditions specific by the user.
* Mark Dense Rank checkbox for continuation of ranks, if not if will skip row number if find similar data to two different rows.

**13. Window**
* Used to define Window-based aggregations of columns in data stream.
* In the expression builder, different types of aggregation that are based on data or time windows (SQL OVER Clause) Such as LEAD, LAG, NTILE, CUMEDIST, RANK etc) can be defined.
* A new field can be generated in your output that includes these aggregations.

**14. Flatten**
* Use the flatten transformation to take array values inside hierarchical structures such as JSON and unroll them into individual rows.
* This process is known as denormalization.

**15. Filter**
* The Filter transforms allows row filtering based upon a condition.
* The output stream includes all rows that matching the filtering condition.
* The filter transformation is similar to a Where Clause in SQL.



