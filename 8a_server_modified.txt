"""Serve the emotion detection application with Flask."""

from flask import Flask, render_template, request
from requests.exceptions import RequestException

from EmotionDetection import emotion_detector

app = Flask(__name__, template_folder="../templates", static_folder="../static")


@app.route("/")
def index():
    """Render the form that submits text to /emotionDetector."""
    return render_template("index.html")


@app.route("/emotionDetector")
def emotion_detector_route():
    """Return emotion scores or a message explaining why analysis failed.

    The supplied JavaScript displays only HTTP 200 responses, so the route
    returns user-facing errors as strings with Flask's default status.
    """
    text_to_analyze = request.args.get("textToAnalyze", "")
    try:
        result = emotion_detector(text_to_analyze)
    except RequestException:
        app.logger.exception("Watson prediction request failed")
        return "Watson is unavailable. Please try again later."

    if result["dominant_emotion"] is None:
        return "Invalid text! Please try again!"

    return (
        f"For the given statement, the system response is 'anger': {result['anger']}, "
        f"'disgust': {result['disgust']}, 'fear': {result['fear']}, "
        f"'joy': {result['joy']} and 'sadness': {result['sadness']}. "
        f"The dominant emotion is {result['dominant_emotion']}."
    )


if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000)
