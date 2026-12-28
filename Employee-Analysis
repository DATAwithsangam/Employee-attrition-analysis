Create database Employee_project;
Use employee_project;
Create Table Attrition_employee(
   Age INT,
   Attrition Varchar(50),
   BuisnessTravel Varchar(50),
   Dailyrate INT,
   Department Varchar(50),
   Distancefromhome INT,
   Education Varchar(50),
   Enviromentsatisfaction INt,
   Gender VArchar(20),
   Jobinvolement INT,
   Joblevel Int,
   Jobrole VARCHAR(50),
   Jobsatisfaction INT,
   Maritalstatus VARCHAR(20),
   Numcompaniesworkes INT,
   Overtime Varchar(20),
   Percentsalaryhike INT,
   performance_rating INT,
   Relationship_satisfaction INT,
   Stock_option_level INT,
   Totalworking_year INT,
   Trainingtimes_lastyear INT,
   Work_life_balance INT,
   Years_at_company INT,
   Years_since_lastpromotion INT,
   Years_sin_currentrole INT,
   Years_withCurrmanager INT
   );
   Create table department_lookup(
     Department Varchar(50),
     Region Varchar(50),
     Department_head Varchar(50),
     Employee_budget Varchar(20),
     Employee_count_target int
--show Tables;
select  count(*) from attrition_employee;
select attrition,
 count(*) As total_employees
from attrition_employee
group by attrition;
select gender,count(*) As total_emp_department
from attrition_employee
where attrition='yes'
group by gender;
select 
case
--when age<30 then 'Young'
    when age Between 30 and 45 then 'Mid'
    Else 'old'
    End as Age_category,
    Count(*) as Total_attrition
    From attrition_employee
    Where attrition='yes'
    Group by age_category;
--select Age_category, count(*) as total_employee
from attrition_employee
where attrition='yes'
group by Age_category;
Set Sql_safe_updates=0;
update attrition_employee
set Age_category=case
when age<30 then 'Young'
    when age Between 30 and 45 then 'Mid'
    Else 'old'
    End;
Select Age, Age_category 
From Attrition_employee 
Limit 10;
select Age_category,
count(*) as  total_attrion
From Attrition_employee
where  Attrition='yes'
Group by Age_category;
select Work_life_balance,count(*)
 as total_attrition
from attrition_employee
where attrition='yes'
group by Dal;
select attrition,avg(Totalworking_year)
from attrition_employee
group by attrition;
select attrition,
avg(Distancefromhome) as avg_distance,
avg(Totalworking_year) as avg_experience
from attrition_employee
group by Attrition;
select
max(years_at_company) as max_years,
min(Years_at_company) as min_years,
avg(years_at_company) as avg_years
from attrition_employee
where Attrition='yes';
select overtime,
count(*) as total,
sum(case when attrition='yes' then 1 else 0 end) as attrition_count,
round((sum(case when attrition='yes' then 1 else 0 end)/ count(*)) * 100,2) as attrition_rate_percent
from attrition_employee
group by overtime;
select maritalstatus,
count(*) as total,
sum(case when attrition='yes' then 1 else 0 end) as attrtion_total,
round((sum( case when attrition='yes' then 1 else 0 end)/ count(*)) * 100,2) as attrition_rate_percet
from attrition_employee
group by Maritalstatus;
select education,avg(years_at_company)
from attrition_employee
where attrition='yes'
group by education;
select Years_since_lastpromotion,
count(*) as total,
sum(case when attrition='yes' then 1 else 0 end) as attrition_count,
round((sum(case when attrition='yes' then 1 else 0 end)/ count(*)) * 100,2) as attrition_rate_percent
from attrition_employee
group by Years_since_lastpromotion;
select 
--case
    when percentsalaryhike between 11 and 14 then '11-14%'
    when percentsalaryhike between 15 and 19 then '15-19%'
    else '20-25%'
    end as hike_group,
    count(*) as total,
    sum(case when attrition='yes' then 1 else 0 end) as attrition_count,
    round(sum(case when attrition='yes' then 1 else 0 end)/count(*)* 100,2) as  attrition_rate
    from attrition_employee
    group by hike_group
    order by hike_group;
--select overtime,education,
count(*) as total,
sum(case when attrition='yes' then 1 else 0 end) as attrtion_total,
round((sum( case when attrition='yes' then 1 else 0 end)/ count(*)) * 100,2) as attrition_rate_percet
from attrition_employee
group by worklife_life_balance;
select Jobinvolement,
case Jobinvolement
    When 1 then 'low'
    when 2 then 'medium'
    when 3 then 'high'
    when 4 then 'very high'
    end as wld_label,
    count(*) as total,
    sum(case when attrition='yes' then 1 else 0 end) as attrition_count,
    round(sum(case when attrition='yes' then 1 else 0 end) /count(*)* 100,2) as attrition_rate
    from attrition_employee
    group by Jobinvolement
    order by Jobinvolement;
  select Department,
    count(*) as total,
    sum(case when overtime='yes' then 1 else 0 end) as attrition_count,
    round(sum(case when overtime='yes' then 1 else 0 end) /count(*)*100,2) as overtimeRate,
    round(avg(distancefromhome),2) as avg_distancefromhome,
    round(avg(percentsalaryhike),2) as avg_salaryhike
    from attrition_employee
    Group by department;
Select
case
   when years_withcurrmanager <=1 then '0-1 yrs'
   when years_withcurrmanager <=3 then '2-3 yrs'
   when years_withcurrmanager <=6 then '4-6 yrs'
   else '7+ yrs'
   end as manager_group,
   count(*) as total,
   sum(case when attrition='yes' then 1 else 0 end) as attrition_count,
   round(sum(case when attrition='yes' then 1 else 0 end)/count(*)* 100,2) as attrition_rate
   from attrition_employee
   group by manager_group
   order by min(Years_withCurrmanager);
  --select performance_rating,
case performance_rating
    When 1 then 'low'
    when 2 then 'good'
    when 3 then 'excellent'
    when 4 then 'outstanding' 
    end as performance,
  count(*) as total,
 sum(case when attrition='yes' then 1 else 0 end) as attrition_count,
 round(sum(case when attrition='yes' then 1 else 0 end)/count(*)* 100.2) attrition_rate
 from attrition_employee
 group by performance_rating
 order by performance_rating;
 select case
   when distancefromhome <= 5 then '1-5km'
   when distancefromhome <= 10 then '6-10km'
   when distancefromhome <= 20 then '11-20km'
   else '21+ km'
   end as distance_grp,
   count(*) as total,
   sum(case when attrition='yes' then 1 else 0 end) as attrition_count,
   round(sum(case when attrition='yes' then 1 else  0 end)/count(*)*100,2) as attrition_rate
   from attrition_employee
   group by distance_grp
   order by Min(Distancefromhome);
   Create view attrition_labeles as
   select
   a.*,
   case when attrition='yes' then 1 else 0 end as attrition_flag,
   case jobinvolement when 1 then 'Low' when 2 then 'Medium' when 3 then 'High' when 4 then 'very high' end as job_involve_label,
   case enviromentsatisfaction when 1 then 'Low' when 2 then 'Medium' when 3 then 'High' when 4 then 'very high' end as env_sat_label,
   case jobsatisfaction when 1 then 'Low' when 2 then 'Medium' when 3 then 'High' when 4 then 'very high' end as job_sat_label,
   case work_life_balance when 1 then 'Bad' when 2 then 'Good' when 3 then 'Better' when 4 then 'Best' end as wlb_label,

case
    when years_withcurrmanager <=1 then '0-1yrs'
    when years_withcurrmanager <=3 then '2-3yrs'
    when years_withcurrmanager <=6 then '4-6yrs'
    else '7+yrs' end as manager_group,
 case
    when years_withcurrmanager <=1 then 1
    when years_withcurrmanager <=3 then 2
    when years_withcurrmanager <=6 then 3
    else 4 end as manager_sort,
case 
    when distancefromhome <=5 then '1-5km'
    when distancefromhome <=10 then '6-10km'
    when distancefromhome <=20 then '11-20km'
    else '21+km' end as distance_grp,
case
    when distancefromhome <=5 then 1
    when distancefromhome <=10 then 2
    when distancefromhome <=20 then 3
    else 4 end as distance_sort
    from attrition_employee a;
    select count(*) from attrition_labeles;
    select * from attrition_labeles limit 10;
    select a.*,d.department
    from attrition_employee a
    left join department_lookup d
    on a.department=d.department;
  
   
   
    
    
    
   
    
        
