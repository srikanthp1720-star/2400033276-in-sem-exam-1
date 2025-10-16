# 2400033276-in-sem-exam-1
insem exam
import React from 'react';

function StudentForm() {
  return (
    <form>
      <input name="name" placeholder="Name" />
      <input name="age" type="number" placeholder="Age" />
      <input name="class" placeholder="Class" />
      <button type="submit">Submit</button>
    </form>
  );
}

export default StudentForm;

import React from 'react';
import { BrowserRouter as Router, Route, Routes } from 'react-router-dom';
import StudentForm from './StudentForm';

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/studentform" element={<StudentForm />} />
      </Routes>
    </Router>
  );
}

export default App;
