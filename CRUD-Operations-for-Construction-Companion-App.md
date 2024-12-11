This document provides app-specific Node.js syntax for performing CRUD (Create, Read, Update, Delete) operations on the database tables used in the **Construction Companion** app. The tables include `estimates`, `tasks`, and `budgets`.

---

## **Estimates Table**

### **CRUD Operations**

#### **Create (Insert)**
Insert a new estimate:
```javascript
const connection = await getConnection();
await connection.execute(
    `INSERT INTO estimates (project_name, estimated_cost, deadline)
     VALUES (:projectName, :estimatedCost, TO_DATE(:deadline, 'YYYY-MM-DD'))`,
    { projectName: 'Project A', estimatedCost: 1000, deadline: '2024-12-31' },
    { autoCommit: true }
);
await closeConnection(connection);
```

#### **Read (Select)**
Fetch all estimates:
```javascript
const connection = await getConnection();
const result = await connection.execute(
    `SELECT id, project_name AS "projectName", estimated_cost AS "estimatedCost", 
            TO_CHAR(deadline, 'YYYY-MM-DD') AS "deadline"
     FROM estimates`
);
console.log(result.rows);
await closeConnection(connection);
```

Fetch a specific estimate by ID:
```javascript
const connection = await getConnection();
const result = await connection.execute(
    `SELECT id, project_name, estimated_cost, deadline
     FROM estimates
     WHERE id = :id`,
    { id: 1 }
);
console.log(result.rows);
await closeConnection(connection);
```

#### **Update**
Update an estimate:
```javascript
const connection = await getConnection();
await connection.execute(
    `UPDATE estimates
     SET project_name = :projectName, estimated_cost = :estimatedCost, 
         deadline = TO_DATE(:deadline, 'YYYY-MM-DD')
     WHERE id = :id`,
    { projectName: 'Updated Project', estimatedCost: 2000, deadline: '2024-11-30', id: 1 },
    { autoCommit: true }
);
await closeConnection(connection);
```

#### **Delete**
Delete an estimate by ID:
```javascript
const connection = await getConnection();
await connection.execute(
    `DELETE FROM estimates
     WHERE id = :id`,
    { id: 1 },
    { autoCommit: true }
);
await closeConnection(connection);
```

---

## **Tasks Table**

### **CRUD Operations**

#### **Create (Insert)**
Insert a new task:
```javascript
const connection = await getConnection();
await connection.execute(
    `INSERT INTO tasks (task_name, assigned_to, due_date, status)
     VALUES (:taskName, :assignedTo, TO_DATE(:dueDate, 'YYYY-MM-DD'), :status)`,
    { taskName: 'Design Phase', assignedTo: 'John Doe', dueDate: '2024-12-31', status: 'In Progress' },
    { autoCommit: true }
);
await closeConnection(connection);
```

#### **Read (Select)**
Fetch all tasks:
```javascript
const connection = await getConnection();
const result = await connection.execute(
    `SELECT id, task_name AS "taskName", assigned_to AS "assignedTo", 
            TO_CHAR(due_date, 'YYYY-MM-DD') AS "dueDate", status
     FROM tasks`
);
console.log(result.rows);
await closeConnection(connection);
```

Fetch a specific task by ID:
```javascript
const connection = await getConnection();
const result = await connection.execute(
    `SELECT id, task_name, assigned_to, due_date, status
     FROM tasks
     WHERE id = :id`,
    { id: 1 }
);
console.log(result.rows);
await closeConnection(connection);
```

#### **Update**
Update a task:
```javascript
const connection = await getConnection();
await connection.execute(
    `UPDATE tasks
     SET task_name = :taskName, assigned_to = :assignedTo, 
         due_date = TO_DATE(:dueDate, 'YYYY-MM-DD'), status = :status
     WHERE id = :id`,
    { taskName: 'Updated Task', assignedTo: 'Jane Doe', dueDate: '2024-10-15', status: 'Completed', id: 1 },
    { autoCommit: true }
);
await closeConnection(connection);
```

#### **Delete**
Delete a task by ID:
```javascript
const connection = await getConnection();
await connection.execute(
    `DELETE FROM tasks
     WHERE id = :id`,
    { id: 1 },
    { autoCommit: true }
);
await closeConnection(connection);
```

---

## **Budgets Table**

### **CRUD Operations**

#### **Create (Insert)**
Insert a new budget:
```javascript
const connection = await getConnection();
await connection.execute(
    `INSERT INTO budgets (project_id, budget_limit, current_spend)
     VALUES (:projectId, :budgetLimit, :currentSpend)`,
    { projectId: 1, budgetLimit: 50000, currentSpend: 10000 },
    { autoCommit: true }
);
await closeConnection(connection);
```

#### **Read (Select)**
Fetch all budgets:
```javascript
const connection = await getConnection();
const result = await connection.execute(
    `SELECT id, project_id AS "projectId", budget_limit AS "budgetLimit", 
            current_spend AS "currentSpend"
     FROM budgets`
);
console.log(result.rows);
await closeConnection(connection);
```

Fetch a specific budget by ID:
```javascript
const connection = await getConnection();
const result = await connection.execute(
    `SELECT id, project_id, budget_limit, current_spend
     FROM budgets
     WHERE id = :id`,
    { id: 1 }
);
console.log(result.rows);
await closeConnection(connection);
```

#### **Update**
Update a budget:
```javascript
const connection = await getConnection();
await connection.execute(
    `UPDATE budgets
     SET budget_limit = :budgetLimit, current_spend = :currentSpend
     WHERE id = :id`,
    { budgetLimit: 60000, currentSpend: 20000, id: 1 },
    { autoCommit: true }
);
await closeConnection(connection);
```

#### **Delete**
Delete a budget by ID:
```javascript
const connection = await getConnection();
await connection.execute(
    `DELETE FROM budgets
     WHERE id = :id`,
    { id: 1 },
    { autoCommit: true }
);
await closeConnection(connection);
```

---

## **Notes**
1. Use the appropriate `id` values in the `WHERE` clause for `UPDATE` and `DELETE` operations.
2. Ensure that all date fields (`deadline`, `due_date`) are formatted as `YYYY-MM-DD` when inserting or updating records.
3. These queries assume the database structure provided above. Adjust the queries if your schema differs.

