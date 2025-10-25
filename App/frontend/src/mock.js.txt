javascript
export const examplePrompts = [
  "Explain quantum computing like I'm five",
  "Write a creative story about a time-traveling cat",
  "What's the best way to learn a new programming language?",
  "Give me some witty jokes about technology"
];
```

### **8. /app/frontend/src/App.js**
```javascript
import { useEffect } from "react";
import "./App.css";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Home from "./pages/Home";

function App() {
  return (
    <div className="App">
      <BrowserRouter>
        <Routes>
          <Route path="/" element={<Home />} />
        </Routes>
      </BrowserRouter>
    </div>
  );
}

export default App;