#### 182- Duplicate Emails
```
select email
from person
group by email
having count(email) >1
```

#### 196- Delete duplicate emails
```
DELETE p1 
FROM Person p1,Person p2
WHERE p1.Email = p2.Email AND p1.Id > p2.Id
```
#### 181- Employees Earning More Than Their Managers
```
select a.name Employee
from Employee a, 
     Employee b
where a.managerid = b.id 
and a.salary > b.salary
```
