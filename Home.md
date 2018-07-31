Welcome to the ef-core-lazy-loading wiki!

The purpose of this repository is to do a performance analysis of the lazy loading features in EF Core 2.1. 

Here's the queries that get executed when hitting /api/students endpoint

```
2018-07-31 09:14:22.725 NDT [5571] LOG:  execute <unnamed>: SELECT s."ID", s."EnrollmentDate", s."FirstMidName", s."LastName"
    FROM "Student" AS s
2018-07-31 09:14:22.794 NDT [5571] LOG:  execute <unnamed>: SELECT COUNT(*)::INT4
    FROM "Enrollment" AS e0
    WHERE $1 = e0."StudentID"
2018-07-31 09:14:22.794 NDT [5571] DETAIL:  parameters: $1 = '1'
2018-07-31 09:14:22.798 NDT [5571] LOG:  statement: DISCARD ALL
2018-07-31 09:14:22.798 NDT [5571] LOG:  execute <unnamed>: SELECT COUNT(*)::INT4
    FROM "Enrollment" AS e0
    WHERE $1 = e0."StudentID"
2018-07-31 09:14:22.798 NDT [5571] DETAIL:  parameters: $1 = '2'
2018-07-31 09:14:22.799 NDT [5571] LOG:  statement: DISCARD ALL
2018-07-31 09:14:22.799 NDT [5571] LOG:  execute <unnamed>: SELECT COUNT(*)::INT4
    FROM "Enrollment" AS e0
    WHERE $1 = e0."StudentID"
2018-07-31 09:14:22.799 NDT [5571] DETAIL:  parameters: $1 = '3'
2018-07-31 09:14:22.799 NDT [5571] LOG:  statement: DISCARD ALL
2018-07-31 09:14:22.799 NDT [5571] LOG:  execute <unnamed>: SELECT COUNT(*)::INT4
    FROM "Enrollment" AS e0
    WHERE $1 = e0."StudentID"
2018-07-31 09:14:22.799 NDT [5571] DETAIL:  parameters: $1 = '4'
2018-07-31 09:14:22.800 NDT [5571] LOG:  statement: DISCARD ALL
2018-07-31 09:14:22.800 NDT [5571] LOG:  execute <unnamed>: SELECT COUNT(*)::INT4
    FROM "Enrollment" AS e0
    WHERE $1 = e0."StudentID"
2018-07-31 09:14:22.800 NDT [5571] DETAIL:  parameters: $1 = '5'
2018-07-31 09:14:22.800 NDT [5571] LOG:  statement: DISCARD ALL
2018-07-31 09:14:22.800 NDT [5571] LOG:  execute <unnamed>: SELECT COUNT(*)::INT4
    FROM "Enrollment" AS e0
    WHERE $1 = e0."StudentID"
2018-07-31 09:14:22.800 NDT [5571] DETAIL:  parameters: $1 = '6'
2018-07-31 09:14:22.800 NDT [5571] LOG:  statement: DISCARD ALL
2018-07-31 09:14:22.801 NDT [5571] LOG:  execute <unnamed>: SELECT COUNT(*)::INT4
    FROM "Enrollment" AS e0
    WHERE $1 = e0."StudentID"
2018-07-31 09:14:22.801 NDT [5571] DETAIL:  parameters: $1 = '7'
2018-07-31 09:14:22.801 NDT [5571] LOG:  statement: DISCARD ALL
2018-07-31 09:14:22.801 NDT [5571] LOG:  execute <unnamed>: SELECT COUNT(*)::INT4
    FROM "Enrollment" AS e0
    WHERE $1 = e0."StudentID"
2018-07-31 09:14:22.801 NDT [5571] DETAIL:  parameters: $1 = '8'
```