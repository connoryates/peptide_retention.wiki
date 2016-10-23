# Needed Perl development

- **The test suite needs to be expanded**
- **Database and tables need to be renamed**
    - Model will need to reflect changes
- ~~Expose correlation end point~~ and deprecate script
- Returned data structures from ```Peptide::Model``` need to be re-organized to allow for multiple algorithm computations and real retention data
- Standardize exception handling
- Create template rendering routes in ```lib/Dashboard/Routes```
- ~~Build and implement caching module~~
- Add more statistical computations
- Clean up any unused or unwanted modules
- Replace ```die``` and ```warn``` statements with ```Carp```
- Create and implement logging
- Create API key management
- Support more than one filter type for Model method ```get_peptide_retention_filtered_data```
    - Filter in database queries instead of in-memory
    - Support algorithm filters
- Refactor correlation route names
- ~~Add length column to database~~

# Systems

- Need a devoted development server
- ~~Implement ```Redis```~~

# Database

- The database schema needs to be re-worked with ```foreign keys``` that reference different retention algorithm computations and real retention time
- Rename database and tables to be more generic