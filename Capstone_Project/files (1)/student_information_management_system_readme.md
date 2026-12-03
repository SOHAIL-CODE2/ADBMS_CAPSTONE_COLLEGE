# Student Information Management System (MongoDB)

A document-oriented NoSQL database project built using **MongoDB** and the **MongoDB Shell (`mongosh`)** to store, manage, query, and analyze student records efficiently.

---

## 📋 Project Details

* **Project Title:** Student Information Management System
* **Submitted By:** Md Sohail
* **Roll No.:** 2601940068
* **Programme:** MCA (Artificial Intelligence & Machine Learning)
* **University:** K.R. Mangalam University
* **Database:** MongoDB 7.0 / Community Server
* **Interface / Tools:** MongoDB Shell (`mongosh`), MongoDB Compass

---

## 🎯 Objectives

1. Create a structured database (`studentDB` / `CollegeDB`) and collection (`students`) using MongoDB.
2. Design a flexible document schema holding personal, academic, array (enrolled courses), and embedded (address) details.
3. Implement complete **CRUD** (Create, Read, Update, Delete) operations.
4. Enforce data integrity using **JSON Schema Validation** and **Unique Indexes**.
5. Perform advanced querying (filtering, projection, sorting, logical operators) and generate summary statistics using the **Aggregation Framework**.

---

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **MongoDB Community Server** | Document-oriented NoSQL database for storing student records as BSON documents. |
| **MongoDB Shell (`mongosh`)** | Command-line interface for executing queries, indexes, and aggregation pipelines. |
| **MongoDB Compass** | Graphical user interface (GUI) for inspecting collections, schemas, and documents. |
| **MongoDB Query Language (MQL)** | Querying, updating, filtering, and aggregating data. |

---

## 🗄️ Database Schema & Design

* **Database Name:** `studentDB`
* **Collection Name:** `students`

### Document Structure
Each student record is stored as a single JSON-like BSON document:

```json
{
  "studentId": "S101",
  "name": "Ananya Kapoor",
  "email": "ananya@example.com",
  "department": "CSE",
  "year": 2,
  "cgpa": 8.8,
  "courses": ["DBMS", "OS"],
  "address": {
    "city": "Ludhiana",
    "state": "Punjab"
  }
}
```

### Field Specifications
* `studentId` *(String)*: Unique identifier for each student (enforced via a unique index).
* `name` *(String)*: Full name of the student.
* `email` *(String)*: Student email address.
* `department` *(String)*: Academic department (e.g., CSE, ECE, ME, IT).
* `year` *(Number)*: Year of study, validated between `1` and `4`.
* `cgpa` *(Number)*: Cumulative Grade Point Average, validated between `0` and `10`.
* `courses` *(Array)*: List of enrolled subjects/courses.
* `address` *(Embedded Document)*: Nested object containing `city` and `state`.

---

## 🚀 Getting Started & Execution Commands

### Prerequisites
* Install [MongoDB Community Server](https://www.mongodb.com/try/download/community)
* Install [MongoDB Shell (`mongosh`)](https://www.mongodb.com/try/download/shell) or [MongoDB Compass](https://www.mongodb.com/try/download/compass)

### Step-by-Step MongoDB Commands

#### 1. Create Database and Collection with Schema Validation
```javascript
use studentDB

db.createCollection("students", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["studentId", "name", "email", "department", "year", "cgpa"],
      properties: {
        studentId: { bsonType: "string" },
        name: { bsonType: "string" },
        email: { bsonType: "string" },
        year: { bsonType: "number", minimum: 1, maximum: 4 },
        cgpa: { bsonType: "number", minimum: 0, maximum: 10 }
      }
    }
  }
})
```

#### 2. Insert Records (Create)
```javascript
db.students.insertMany([
  { studentId: "S101", name: "Ananya Kapoor", email: "ananya@example.com", department: "CSE", year: 2, cgpa: 8.8, courses: ["DBMS", "OS"], address: { city: "Ludhiana", state: "Punjab" } },
  { studentId: "S102", name: "Vikram Joshi", email: "vikram@example.com", department: "ECE", year: 3, cgpa: 9.3, courses: ["DSP", "VLSI"], address: { city: "Pune", state: "Maharashtra" } },
  { studentId: "S103", name: "Sneha Reddy", email: "sneha@example.com", department: "CSE", year: 1, cgpa: 7.2, courses: ["C", "Maths"], address: { city: "Hyderabad", state: "Telangana" } },
  { studentId: "S104", name: "Arjun Nair", email: "arjun@example.com", department: "ME", year: 4, cgpa: 8.4, courses: ["Thermodynamics"], address: { city: "Kochi", state: "Kerala" } },
  { studentId: "S105", name: "Meera Iyer", email: "meera@example.com", department: "IT", year: 2, cgpa: 6.7, courses: ["DBMS", "Networks"], address: { city: "Chennai", state: "Tamil Nadu" } }
])

db.students.countDocuments()
```

#### 3. Query Records (Read, Filter, Project & Sort)
```javascript
// Find all CSE students with specific fields
db.students.find({ department: "CSE" }, { _id: 0, studentId: 1, name: 1, cgpa: 1 })

// Find students with CGPA > 8 sorted in descending order
db.students.find({ cgpa: { $gt: 8 } }, { _id: 0, name: 1, cgpa: 1 }).sort({ cgpa: -1 })
```

#### 4. Update Records (Update)
```javascript
// Update CGPA for student S103
db.students.updateOne({ studentId: "S103" }, { $set: { cgpa: 7.8 } })

// Verify update
db.students.find({ studentId: "S103" }, { _id: 0, name: 1, cgpa: 1 })
```

#### 5. Delete Records (Delete)
```javascript
// Delete student S105
db.students.deleteOne({ studentId: "S105" })

// Confirm remaining document count
db.students.countDocuments()
```

#### 6. Create Unique Index & Run Aggregation
```javascript
// Prevent duplicate student IDs
db.students.createIndex({ studentId: 1 }, { unique: true })

// Group students by department and calculate total count & average CGPA
db.students.aggregate([
  { $group: { _id: "$department", total: { $sum: 1 }, avgCgpa: { $avg: "$cgpa" } } },
  { $sort: { _id: 1 } }
])
```

---

## 📊 Key Results & Outcomes

* **Data Integrity:** JSON Schema validation successfully prevents insertion of out-of-range values (e.g., `year` outside 1–4 or `cgpa` outside 0–10), and the unique index on `studentId` blocks duplicate student records.
* **Efficient Retrieval:** Embedded documents and arrays eliminate the need for complex multi-table joins when querying student courses or locations.
* **Analytics:** The MongoDB aggregation pipeline computes department-level student counts and average CGPAs directly within the database engine.

---

## 🔮 Future Scope

* Expand the database with dedicated collections for `courses`, `faculty`, and `examResults`.
* Build a full-stack web interface using **Node.js / Express** or **Python / FastAPI** connected via official MongoDB drivers.
* Implement Role-Based Access Control (RBAC) for administrators, faculty, and students.

---

## 📚 References

* [MongoDB Official Documentation](https://www.mongodb.com/docs/)
* [MongoDB Shell (`mongosh`) Guide](https://www.mongodb.com/docs/mongodb-shell/)
* [MongoDB Aggregation Pipeline](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/)