## Exercise 07 (Mongodb)


# 1. Create Database & Collection
use dugsiiye

db.createCollection("students")


# 2. Insert at least 3 Student

```

db.students.insertMany([
  {
    name: "Ayaan Mohamed",
    age: 20,
    email: "ayaan@gmail.com",
    courses: ["Math", "Physics"]
  },
  {
    name: "Khalid Said",
    age: 22,
    email: "khalid@yahoo.com",
    courses: ["Biology", "Chemistry"]
  },
  {
    name: "Nasteexo Abdi",
    age: 19,
    email: "nasteexo@gmail.com",
    courses: ["English", "History"]
  }
])

```

# 3. View Data (find)

db.students.find()


# 4. Update Student Email

db.students.updateOne(
  { name: "Ayaan Mohamed" },
  { $set: { email: "ayaan_new@gmail.com" } }
)


# 5. Delete One Student

db.students.deleteOne(
  { name: "Khalid Said" }
)

# 6. (Optional) Insert Student with Nested Address

db.students.insertOne({
  name: "Ali Hassan",
  age: 23,
  email: "ali@gmail.com",
  courses: ["IT", "Programming"],
  address: {
    city: "Mogadishu",
    district: "Hodan"
  }
})