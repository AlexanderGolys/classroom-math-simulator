# Classroom Math Simulator

A multi-model mathematical reasoning CLI with a React preview UI for exploring and simulating mathematical concepts in an educational environment.

## Project Structure

This is a **two-part system**:

### 1. **Backend (CLI)** - `backend/`
- Python-based command-line interface
- Multi-model mathematical reasoning engine
- Support for various mathematical solvers and symbolic computation
- Exports results in JSON/structured formats for frontend consumption
- *Development status: In progress*

### 2. **Frontend (React UI)** - `frontend/`
- React-based interactive preview and visualization
- Real-time interaction with the CLI backend
- Educational UI for exploring mathematical concepts
- Visualization of mathematical computations and results

## Getting Started

### Backend Setup
```bash
cd backend
# Install dependencies and follow backend-specific README
```

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

## Development Workflow

1. **CLI First**: Develop and test mathematical reasoning in the backend
2. **Frontend Integration**: Connect React UI to CLI output
3. **Iterative Refinement**: Build educational features based on mathematical capabilities

## Tech Stack

- **Backend**: Python (mathematical libraries, symbolic computation)
- **Frontend**: React, Node.js
- **Version Control**: Git

## License

MIT

## Notes

This project prioritizes clean separation of concerns: the CLI backend handles all mathematical logic, while the React frontend provides an accessible interface for exploration and learning.
