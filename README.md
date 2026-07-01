# Lesson-26
from datetime import datetime
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/')
def home():
    return jsonify({
        "status": "success",
        "message": "Flask loyihasiga xush kelibsiz!",
        "available_routes": ["/", "/time"]
    })

@app.route('/time')
def get_time():
    current_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    return jsonify({
        "status": "success",
        "current_time": current_time
    })

if __name__ == '__main__':
    app.run(debug=True)
