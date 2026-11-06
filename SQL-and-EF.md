# SQL and EF

## DbContext 

* DbContext is the bridge between your C# code and the database.  
* It manages: Database connections, Querying (via LINQ → SQL), Change tracking, Saving changes

public class POHDbContext : DbContext
 {
     public POHDbContext(DbContextOptions<POHDbContext> options) : base(options) { }

     public DbSet<Patient> Patients { get; set; }
     public DbSet<Appointment> Appointments { get; set; }

     protected override void OnModelCreating(ModelBuilder modelBuilder)
     {
         modelBuilder.Entity<Patient>()
             .HasIndex(p => p.MRN).IsUnique();  // MRN = Medical Record Number
     }
 }
 builder.Services.AddDbContext<POHDbContext>(options =>
     options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

## Avoid the N+1 Query Problem

Lazy loading can cause an N+1 query problem: one query loads a list of parent records, then accessing a related property triggers an additional query for each parent record.

var patients = await _context.Patients.ToListAsync(); // 1 query
foreach (var patient in patients)
{
    var observations = patient.Observations; // 1 query per patient
}

## Issue
* If 100 patients are returned, this becomes 101 database queries: one for patients plus 100 for observations. This can severely slow the application and overload the database.

## Fix 
* Use eager loading when the related data is needed: Include() loads patients and their observations together, avoiding per-patient lazy-load queries. For more control, use explicit loading only for the specific records whose related data is actually required.

var patients = await _context.Patients
    .Include(patient => patient.Observations)
    .ToListAsync();


## SQL - Types of Indexes 

* Clustered - Determines the physical order of table rows; one per table, usually on the primary key. 
* Non-clustered - A separate structure that points to table rows.
* Filtered - An index on a subset of rows, such as WHERE IsDeleted = 0.
* Covering - An index that contains all columns needed by a query, potentially using INCLUDE to avoid key lookups. 

## SQL - JOIN Types Summary 

* INNER JOIN - Returns only matching rows from both sides.
* LEFT JOIN - Returns all rows from the left and matching rows from the right; right-side columns are NULL when there is no match.
* RIGHT JOIN - Returns all rows from the right and matching rows from the left; left-side columns are NULL when there is no match.
* FULL OUTER JOIN - Returns all rows from both sides, with NULL for missing matches.
* CROSS JOIN - Returns every combination of rows from both sides.
* CROSS APPLY - Evaluates the right-side table expression for each left row and excludes left rows with no result.
* OUTER APPLY - Evaluates the right-side table expression for each left row and retains left rows with no result, using NULL for right-side columns.


## Rules for SP 

* Use SET NOCOUNT ON in all SPs (seen throughout POH-BS) 
   SET NOCOUNT ON;
* Avoid SELECT * — specify columns
   SELECT PatientId, Status, EffectiveDateTime  -- not SELECT *
* Use pagination (seen in POH-BS search SPs)
   OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY;
* Use EXISTS instead of COUNT for existence checks
   IF EXISTS (SELECT 1 FROM Observation WHERE ObservationId = @Id AND IsDeleted = 0)
* Avoid functions on indexed columns in WHERE clause
   WHERE CreatedDate >= @StartDate          -- ✅ index can be used
   WHERE YEAR(CreatedDate) = 2024           -- ❌ index not used
* BEGIN TRANSACTION / COMMIT / ROLLBACK
  SET XACT_ABORT ON, automatically rolls back the whole transaction on any error

## Normalization

* 1NF - Each column contains atomic values, with no repeating groups.
* 2NF - Meets 1NF, and every non-key attribute depends on the whole candidate key, not just part of a composite key.
* 3NF - Meets 2NF, and non-key attributes do not depend transitively on a candidate key through another non-key attribute.
* BCNF - Every determinant is a candidate key.

## ACID

* Atomicity - All-or-nothing: either all changes in a transaction commit, or none do.
* Consistency - A transaction moves the database from one valid state to another, preserving defined constraints.
* Isolation - Concurrent transactions are protected from interfering with one another, to the degree provided by the isolation level.
* Durability - Committed data survives crashes and failures.

## Dapper vs. EF Core vs. ADO.NET

* Speed - ADO.NET has low overhead; Dapper adds lightweight mapping overhead; EF Core adds ORM features that can increase overhead. Actual performance depends on the query and workload.
* Control over SQL - ADO.NET and Dapper give full control over SQL. EF Core generates SQL for LINQ queries but also supports raw SQL.
* Object mapping - ADO.NET generally requires manual mapping; Dapper and EF Core provide automatic mapping.
* Migrations - EF Core supports migrations; ADO.NET and Dapper do not provide built-in migration tools.
* Change tracking - EF Core supports change tracking; ADO.NET and Dapper do not.
* Ideal for - ADO.NET suits low-level control, Dapper suits SQL- or stored-procedure-heavy applications, and EF Core suits CRUD operations and rapid development.

POH-BS uses Dapper exclusively, a common choice when DBAs manage SQL and stored procedures and developers call them from application code.

## Repository Pattern + Result Pattern

* Repository Pattern - Encapsulates database access behind a defined interface, separating data access from application logic.
* Result Pattern - Uses FluentResults to return a Result<T>, representing either success with a value or failure with an error.
* Error handling - Callers inspect the result at each layer and handle failures explicitly. Unexpected exceptions may still occur and should be handled appropriately rather than silently swallowed.

## Interview Questions

* DbContext lifetime - Typically scoped: one instance per HTTP request. Use a separate instance for each unit of work and avoid sharing it across threads.
* Tracking vs. No-Tracking - Use AsNoTracking() for read-only queries when change tracking is not needed.
* N+1 Problem - Avoid per-record queries by using Include(), a projection, or a JOIN-based stored procedure where appropriate.
* Migrations - Use dotnet ef migrations add for EF Core migrations; POH uses raw SQL scripts.
* Transactions - Use BEGIN TRY, BEGIN TRANSACTION, COMMIT, and ROLLBACK for error handling and transaction control.
* Isolation level - SQL Server commonly defaults to READ COMMITTED, though it can be configured. SNAPSHOT uses row versioning to reduce read locks; writes still require locks.
* Soft Delete - POH uses IsDeleted = 1 to mark records as deleted instead of physically deleting them.
* SET NOCOUNT ON - Suppresses "N rows affected" messages; used in POH stored procedures.
* SET XACT_ABORT ON - Causes the transaction to be rolled back for most runtime errors; used in POH write stored procedures.
* CROSS APPLY - Evaluates a right-side table expression for each left row; used in POH with table-valued functions such as age calculation.
* What ORM does POH-BS use? - Dapper, a micro-ORM used through IResilientDbConnection.
* Why Dapper over EF Core? - It offers direct SQL control and low mapping overhead, and supports DBA-owned stored procedures.
* How are stored procedures called? - Use conn.QueryAsync<T>(spName, parameters, commandType: CommandType.StoredProcedure).
* How are output parameters read? - Use parameters.TryGetSafe<T>("ParamName").
* How are bulk lists passed? - Use table-valued parameters, such as DataTable.AsTableValuedParameter(...).
* How is the return code checked? - Read parameters.TryGetSafe<int>("ReturnValue"), then handle codes such as 0 or -2 according to the stored procedure's contract.
* How are multiple result sets read? - Use QueryMultipleAsync, then call multi.ReadAsync<T>() for each result set.
* What pattern wraps database calls? - RepositoryBase<T> provides methods such as QueryListAsync, QuerySingleAsync, and ExecuteStoredProcedureAsync.
* How is performance measured? - A Stopwatch measures stored procedure call duration, with results recorded in structured logs.
* What is SET XACT_ABORT ON? - It causes most runtime errors to terminate and roll back the transaction. POH-BS uses it in write stored procedures.
* What is FluentResults? - A library for returning Result.Ok(value) or Result.Fail("reason") to represent success or expected failure explicitly; unexpected exceptions can still occur.







	 
	 
	 
	 