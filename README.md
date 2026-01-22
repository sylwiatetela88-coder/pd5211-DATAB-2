**Schema (MySQL v5.7)**

    CREATE TABLE patients (
      patient_id INT PRIMARY KEY,
      name VARCHAR(255),
      age INT,
      gender CHAR(1)
    );
     
     CREATE TABLE tests (
       test_id INT PRIMARY KEY,
       patient_id INT,
       test_name VARCHAR(100),
       result DECIMAL(10,2),
       test_date DATE,
       FOREIGN KEY (patient_id)
    REFERENCES patients(patient_id)
    );
    
    INSERT INTO patients (patient_id, name, age, gender) VALUES
    (1,'John Doe',30,'M'),
    (2,'Jane Smith',25,'F'),
    (3,'James Brown',45,'M'),
    (4,'Emily Davis',35,'F');
    
    INSERT INTO tests (test_id, patient_id, test_name, result, test_date) VALUES
    (1,1,'Blood Sugar',110.50,'2023-10-01'),
    (2,2,'Blood Sugar',85.00,'2023-10-02'),
    (3,3,'Cholesterol',210.00,'2023-10-03'),
    (4,4,'Vitamin D',25.00,'2023-10-04'),
    (5,1,'Vitamin D',35.00,'2023-10-05'),
    (6,2,'Cholesterol',190.00,'2023-10-06');

---

**Query #1**

    -- a. Imię, wynik, data poziomu cukru 
    SELECT p.name, t.result, t.test_date 
    FROM patients p
    INNER JOIN tests t ON p.patient_id = t.patient_id 
    WHERE t.test_name = 'Blood Sugar' 
    ORDER BY p.name ASC;

| name       | result | test_date  |
| ---------- | ------ | ---------- |
| Jane Smith | 85.0   | 2023-10-02 |
| John Doe   | 110.5  | 2023-10-01 |

---
**Query #2**

    
    
    -- b.Średni wynik dla badania cukru
    SELECT AVG(result) AS avg_blood_sugar 
    FROM tests 
    WHERE test_name='Blood Sugar';

| avg_blood_sugar |
| --------------- |
| 97.75           |

---
**Query #3**

    
    
    -- c.Pacjent z najwyższym cholesterolem
    SELECT p.name, t.test_date 
    FROM patients p
    INNER JOIN tests t ON p.patient_id = t.patient_id 
    WHERE t.test_name = 'Cholesterol' 
    AND t.result = (SELECT MAX(result) 
    FROM tests WHERE test_name = 'Cholesterol');

| name        | test_date  |
| ----------- | ---------- |
| James Brown | 2023-10-03 |

---
**Query #4**

    
    
    -- d.Liczba badań na pacjenta (COUNT + GROUP BY)
    SELECT p.name, COUNT(t.test_id) AS total_tests 
    FROM patients p
    INNER JOIN tests t ON p.patient_id = t.patient_id 
    GROUP BY p.patient_id, p.name;

| name        | total_tests |
| ----------- | ----------- |
| John Doe    | 2           |
| Jane Smith  | 2           |
| James Brown | 1           |
| Emily Davis | 1           |

---
**Query #5**

    
    
    -- e.Klasyfikacja wyników
    SELECT p.name, t.test_name,
    	CASE
        		WHEN t.test_name = 'Blood Sugar' AND t.result < 100 THEN 'Normalny'
                WHEN t.test_name = 'Blood Sugar' AND t.result > 100 THEN 'Wysoki'
                WHEN t.test_name = 'Cholesterol' AND t.result < 200 THEN 'Normalny'
                WHEN t.test_name = 'Cholesterol' AND t.result >= 200 THEN 'Wysoki'
                ELSE 'Brak normy'
    	END AS result_status 
    FROM patients p
    INNER JOIN tests t ON p.patient_id = t.patient_id;

| name        | test_name   | result_status |
| ----------- | ----------- | ------------- |
| John Doe    | Blood Sugar | Wysoki        |
| Jane Smith  | Blood Sugar | Normalny      |
| James Brown | Cholesterol | Wysoki        |
| Emily Davis | Vitamin D   | Brak normy    |
| John Doe    | Vitamin D   | Brak normy    |
| Jane Smith  | Cholesterol | Normalny      |

---
**Query #6**

    
    
    -- f.Pacjenci z badaniami "Blood Sugar" i "Vitamin D" (HAVINF COUNT DISTINCT)
    SELECT p.name
    FROM patients p
    INNER JOIN tests t ON p.patient_id = t.patient_id
    WHERE t.test_name IN ('Blood Sugar', 'Vitamin D')
    GROUP BY p.patient_id, p.name
    HAVING COUNT(DISTINCT t.test_name) = 2;

| name     |
| -------- |
| John Doe |

---

[View on DB Fiddle](https://www.db-fiddle.com/)# pd5211-DATAB-2
