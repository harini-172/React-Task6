# React-Task6
App.jsx

import React, { useState } from "react";
import "./App.css";

function App() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [course, setCourse] = useState("");
  const [mode, setMode] = useState("Online");

  const [enrolledStudents, setEnrolledStudents] = useState([]);

  const courses = [
    "Full Stack Development",
    "Python Programming",
    "Data Science",
    "Artificial Intelligence",
    "Web Development",
    "UI/UX Design"
  ];

  const handleEnroll = (e) => {
    e.preventDefault();

    const newStudent = {
      id: Date.now(),
      name,
      email,
      course,
      mode
    };

    setEnrolledStudents([
      ...enrolledStudents,
      newStudent
    ]);

    setName("");
    setEmail("");
    setCourse("");
    setMode("Online");
  };

  const handleDelete = (id) => {
    setEnrolledStudents(
      enrolledStudents.filter((student) => student.id !== id)
    );
  };

  return (
    <div className="app">
      <div className="container">

        <header className="header">
          <span className="tag">✦ LEARN • GROW • SUCCEED</span>
          <h1>SkillUp Academy</h1>
          <p>Start learning today. Build your future tomorrow.</p>
        </header>

        <div className="enrollment-card">
          <h2>🎓 Course Enrollment</h2>
          <p className="subtitle">
            Fill in your details to enroll in your favourite course.
          </p>

          <form onSubmit={handleEnroll}>

            <label>Student Name</label>
            <input
              type="text"
              placeholder="Enter your full name"
              value={name}
              onChange={(e) => setName(e.target.value)}
              required
            />

            <label>Email Address</label>
            <input
              type="email"
              placeholder="Enter your email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
            />

            <label>Select Your Course</label>
            <select
              value={course}
              onChange={(e) => setCourse(e.target.value)}
              required
            >
              <option value="">-- Choose a course --</option>

              {courses.map((item) => (
                <option key={item} value={item}>
                  {item}
                </option>
              ))}
            </select>

            <label>Learning Mode</label>
            <div className="mode-options">
              <label className="mode">
                <input
                  type="radio"
                  value="Online"
                  checked={mode === "Online"}
                  onChange={(e) => setMode(e.target.value)}
                />
                💻 Online
              </label>

              <label className="mode">
                <input
                  type="radio"
                  value="Offline"
                  checked={mode === "Offline"}
                  onChange={(e) => setMode(e.target.value)}
                />
                🏫 Offline
              </label>
            </div>

            <button type="submit">
              Enroll Now →
            </button>

          </form>
        </div>

        <div className="enrolled-section">
          <div className="section-heading">
            <div>
              <h2>📚 Enrolled Students</h2>
              <p>Recently registered learners</p>
            </div>

            <span className="count">
              {enrolledStudents.length} Enrolled
            </span>
          </div>

          {enrolledStudents.length === 0 ? (
            <div className="empty">
              <span>📖</span>
              <h3>No enrollments yet</h3>
              <p>Be the first to join a course!</p>
            </div>
          ) : (

            <div className="student-list">

              {enrolledStudents.map((student) => (
                <div className="student-card" key={student.id}>

                  <div className="student-top">
                    <div className="avatar">
                      {student.name.charAt(0).toUpperCase()}
                    </div>

                    <div className="student-info">
                      <h3>{student.name}</h3>
                      <p>{student.email}</p>
                    </div>

                    <button
                      className="delete-btn"
                      onClick={() => handleDelete(student.id)}
                      type="button"
                    >
                      ✕
                    </button>
                  </div>

                  <div className="course-details">
                    <span>📘 {student.course}</span>
                    <span>🌐 {student.mode}</span>
                  </div>

                  <div className="enrolled-label">
                    ✓ Successfully Enrolled
                  </div>

                </div>
              ))}

            </div>
          )}
        </div>

      </div>
    </div>
  );
}

export default App;
App.css

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Segoe UI", sans-serif;
  background: linear-gradient(135deg, #172554, #4338a5, #8b5cf6);
  min-height: 100vh;
}

.app {
  min-height: 100vh;
  padding: 35px 15px;
}

.container {
  max-width: 700px;
  margin: auto;
}

.header {
  text-align: center;
  color: white;
  margin-bottom: 30px;
}

.tag {
  display: inline-block;
  padding: 8px 18px;
  background: rgba(255,255,255,0.2);
  border-radius: 30px;
  font-size: 12px;
  letter-spacing: 1px;
  margin-bottom: 15px;
}

.header h1 {
  font-size: 38px;
  margin-bottom: 10px;
}

.header p {
  color: #e0e7ff;
}

.enrollment-card,
.enrolled-section {
  background: white;
  padding: 30px;
  border-radius: 20px;
  margin-bottom: 25px;
  box-shadow: 0 15px 40px rgba(0,0,0,0.2);
}

.enrollment-card h2,
.enrolled-section h2 {
  color: #29245a;
  margin-bottom: 10px;
}

.subtitle {
  color: #999;
  font-size: 14px;
  margin-bottom: 20px;
}

form label {
  display: block;
  color: #39335d;
  font-weight: 600;
  margin: 17px 0 8px;
}

form > input,
form > select {
  width: 100%;
  padding: 13px;
  border: 1px solid #dedcf0;
  border-radius: 10px;
  font-size: 14px;
  outline: none;
  background: white;
}

form > input:focus,
form > select:focus {
  border-color: #7653d6;
  box-shadow: 0 0 0 3px #eee9ff;
}

.mode-options {
  display: flex;
  gap: 15px;
}

.mode {
  flex: 1;
  display: flex !important;
  align-items: center;
  gap: 8px;
  padding: 12px;
  background: #f6f3ff;
  border-radius: 10px;
  cursor: pointer;
  margin: 5px 0 !important;
}

.mode input {
  accent-color: #7044c5;
}

form button {
  width: 100%;
  padding: 15px;
  margin-top: 25px;
  background: linear-gradient(120deg, #5543c5, #9460df);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

form button:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px #d9c9f7;
}

.section-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.section-heading p {
  color: #999;
  font-size: 13px;
  margin-top: 5px;
}

.count {
  background: #eee9ff;
  color: #6545b8;
  padding: 9px 13px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: bold;
  white-space: nowrap;
}

.empty {
  text-align: center;
  padding: 35px;
  background: #f8f7ff;
  border-radius: 12px;
  color: #888;
}

.empty span {
  font-size: 35px;
}

.empty h3 {
  color: #44356b;
  margin: 10px 0;
}

.student-card {
  border: 1px solid #e9e3f5;
  padding: 18px;
  border-radius: 14px;
  margin-bottom: 15px;
  background: #fcfbff;
  transition: 0.3s;
}

.student-card:hover {
  border-color: #9470dc;
  transform: translateY(-2px);
}

.student-top {
  display: flex;
  align-items: center;
  gap: 12px;
}

.avatar {
  width: 45px;
  height: 45px;
  border-radius: 50%;
  background: #7954c8;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  font-weight: bold;
}

.student-info {
  flex: 1;
  min-width: 0;
}

.student-info h3 {
  color: #30264e;
}

.student-info p {
  color: #999;
  font-size: 12px;
  overflow-wrap: anywhere;
}

.delete-btn {
  border: none;
  background: #ffe9ec;
  color: #e14d65;
  padding: 8px 12px;
  border-radius: 8px;
  cursor: pointer;
}

.course-details {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 18px 0 12px;
}

.course-details span {
  background: #f0ebff;
  color: #6849ae;
  padding: 8px 12px;
  border-radius: 8px;
  font-size: 12px;
}

.enrolled-label {
  color: #17945c;
  font-size: 13px;
  font-weight: 600;
}

@media (max-width: 480px) {
  .enrollment-card,
  .enrolled-section {
    padding: 20px;
  }

  .header h1 {
    font-size: 29px;
  }

  .section-heading {
    align-items: flex-start;
    flex-direction: column;
  }
}
