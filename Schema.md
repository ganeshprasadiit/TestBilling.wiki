DROP TABLE REGIONS;
DROP TABLE COUNTRIES;
DROP TABLE LOCATIONS;
DROP TABLE DEPARTMENTS;
DROP TABLE JOBS;
DROP TABLE EMPLOYEES;
DROP TABLE JOB_HISTORY;

CREATE TABLE REGIONS
    ( region_id      NUMBER 
       CONSTRAINT  region_id_nn NOT NULL 
    , region_name    VARCHAR2(25) 
    );
CREATE UNIQUE INDEX reg_id_pk ON regions (region_id);
ALTER TABLE regions ADD ( CONSTRAINT reg_id_pk PRIMARY KEY (region_id));

CREATE TABLE COUNTRIES 
    ( 	country_id      CHAR(2)  CONSTRAINT  country_id_nn NOT NULL, 
		country_name    VARCHAR2(40), 
		region_id       NUMBER, 
		CONSTRAINT     	country_c_id_pk  
						PRIMARY KEY (country_id) 
    ); 

CREATE TABLE LOCATIONS
    ( 	
        location_id    NUMBER(4) , 
		street_address VARCHAR2(40),
		postal_code    VARCHAR2(12), 
		city       VARCHAR2(30)	CONSTRAINT loc_city_nn  NOT NULL, 
		state_province VARCHAR2(25), 
		country_id     CHAR(2),
		CONSTRAINT loc_id_pk PRIMARY KEY (location_id)
    );

CREATE TABLE departments
    ( department_id    NUMBER(4)
    , department_name  VARCHAR2(30)
	CONSTRAINT  dept_name_nn  NOT NULL
    , manager_id       NUMBER(6)
    , location_id      NUMBER(4)
    ) ;

CREATE TABLE jobs
    ( job_id         VARCHAR2(10)
    , job_title      VARCHAR2(35)
	CONSTRAINT     job_title_nn  NOT NULL
    , min_salary     NUMBER(6)
    , max_salary     NUMBER(6)
    ) ;	
	
CREATE TABLE employees
    ( 	employee_id    NUMBER(6), 
		first_name     VARCHAR2(20), 
		last_name      VARCHAR2(25) CONSTRAINT     emp_last_name_nn  NOT NULL, 
		email          VARCHAR2(25) CONSTRAINT     emp_email_nn  NOT NULL, 
		phone_number   VARCHAR2(20), 
		hire_date      DATE CONSTRAINT     emp_hire_date_nn  NOT NULL, 
		job_id         VARCHAR2(10) CONSTRAINT     emp_job_nn  NOT NULL, 
		salary         NUMBER(8,2), 
		commission_pct NUMBER(2,2), 
		manager_id     NUMBER(6), 
		department_id  NUMBER(4)
    ) ;	
	
CREATE TABLE job_history
    ( 	employee_id   NUMBER(6) CONSTRAINT    jhist_employee_nn  NOT NULL, 
		start_date    DATE CONSTRAINT    jhist_start_date_nn  NOT NULL, 
		end_date      DATE CONSTRAINT    jhist_end_date_nn  NOT NULL, 
		job_id        VARCHAR2(10) CONSTRAINT    jhist_job_nn  NOT NULL, 
		department_id NUMBER(4)
	) ;
