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
	 
	 
	 
	 