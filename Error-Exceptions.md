Error Code Category Table. Use this table to identify the error/exception cause. This provides a broad reasons for the error/exception thrown by the package.


***


| Error Code | Category                  | Description                                                                    |
|------------|---------------------------|--------------------------------------------------------------------------------|
| 1020101   | Field Validation         | The specified field doesn't exist in the database model.                       |
| 1020102   | Field Validation         | The specified field cannot be inserted manually.                              |
| 1020103   | Field Validation         | The specified field doesn't exist in the database model (for selection).       |
| 1020104   | Field Validation         | The specified field doesn't exist in the database model (for update).          |
| 1020105   | Field Validation         | The specified field cannot be mass-updated.                                   |
| 1020106   | Field Validation         | Missing condition for update operation.                                       |
| 1020107   | Field Validation         | Missing condition for delete operation.                                       |
| 1020108   | Field Validation         | The specified field doesn't exist in the database model (for selectOne).     |
| 1020109   | Field Validation         | The specified field doesn't exist in the database model (for updateOne).      |
| 1020110   | Field Validation         | The specified field cannot be updated (for updateOne).                         |
| 1020111   | Field Validation         | Missing condition for updateOne operation.                                     |
| 1020112   | Field Validation         | Missing condition for deleteOne operation.                                     |
| 1020201   | Database Structure        | Unable to insert data into a view structure.                                 |
| 1020202   | Database Structure        | Unable to update data in a view structure.                                   |
| 1020203   | Database Structure        | Unable to delete data in a view structure.                                   |
| 1020204   | Database Structure        | Unable to update data in a view structure (for updateOne).                     |
| 1020205   | Database Structure        | Unable to delete data in a view structure (for deleteOne).                     |
| 1020301   | Data Retrieval            | No data found in the database (for selectOne).                               |


As for now, this is not stable and might change later in future. Once we reach stability, we shall remove the end message. Thank you for your understanding.