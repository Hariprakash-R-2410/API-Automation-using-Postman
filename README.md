# 🚀 API Automation using Postman

## 📌 Project Overview
This project demonstrates API testing and basic automation using Postman.  
It covers validation of REST APIs including request handling, response validation, and test scripting.

The goal of this project is to showcase practical knowledge of API testing and automation workflows.

---

## 🛠️ Tools & Technologies
- Postman
- REST APIs
- JSON
- JavaScript (Postman test scripts)
- Newman (for CLI execution - planned)

---

## 📂 Project Structure
- Postman Collection (API requests & tests)
- Environment file (if applicable)
- Test scripts inside Postman

---

## ✅ Test Scenarios Covered
- Validate GET API requests (status code, response body)
- Validate POST API requests (data creation)
- Status code validation (200, 201, etc.)
- Response time validation
- JSON response validation
- Basic negative testing (invalid inputs)

---

## 🧪 Sample Test Script (Postman)
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response has required field", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property("id");
});
