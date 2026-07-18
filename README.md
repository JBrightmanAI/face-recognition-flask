Face Recognition Flask App
=========================

This project is a full-stack face recognition web application built with Flask (backend) and React (frontend). It allows users to recognize faces from webcam images using a database of known people.

## Features

- Real-time face recognition using webcam
- RESTful API backend with Flask
- React-based frontend for user interaction
- Easy addition of known people for recognition

## Folder Structure

```
Face-Recognition-Flask/
├── flask-backend/
│   ├── app.py              # Main Flask application
│   ├── face_rec.py         # Face recognition logic
│   ├── requirements.txt    # Python dependencies
│   ├── Procfile            # For deployment (e.g., Heroku)
│   └── known-people/       # Images of known people
├── flask-frontend/
│   ├── package.json        # Frontend dependencies
│   ├── public/
│   │   └── index.html      # Main HTML file
│   └── src/
│       ├── App.js          # Main React component
│       ├── components/
│       │   └── webcam.js   # Webcam capture component
│       └── ...             # Other React files
└── README.md               # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.7+
- Node.js & npm

### Backend Setup

1. Navigate to the backend folder:
	```sh
	cd flask-backend
	```
2. Install Python dependencies:
	```sh
	pip install -r requirements.txt
	```
3. Run the Flask server:
	```sh
	python app.py
	```

### Frontend Setup

1. Navigate to the frontend folder:
	```sh
	cd flask-frontend
	```
2. Install Node dependencies:
	```sh
	npm install
	```
3. Start the React development server:
	```sh
	npm start
	```

## Usage

1. Open the frontend in your browser (usually at `http://localhost:3000`).
2. Use the webcam to capture an image.
3. The backend will process the image and return the recognized person's name (if found in `known-people`).

## Adding Known People

Add images of known people to the `flask-backend/known-people/` directory. The filename should be the person's name (e.g., `John_Doe.jpg`).

## Deployment

You can deploy the backend using services like Heroku (see `Procfile`).

## License

This project is licensed under the MIT License.
