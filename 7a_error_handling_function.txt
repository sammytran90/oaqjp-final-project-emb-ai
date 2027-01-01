"""Emotion detection using Watson NLP."""

import json

import requests


def emotion_detector(text_to_analyze):
    """Return emotion scores, or None for every field if the text is invalid."""
    names = ("anger", "disgust", "fear", "joy", "sadness")
    invalid_result = dict.fromkeys((*names, "dominant_emotion"), None)
    if not text_to_analyze or not text_to_analyze.strip():
        return invalid_result

    url = (
        "https://sn-watson-emotion.labs.skills.network"
        "/v1/watson.runtime.nlp.v1/NlpService/EmotionPredict"
    )
    headers = {"grpc-metadata-mm-model-id": "emotion_aggregated-workflow_lang_en_stock"}
    payload = {"raw_document": {"text": text_to_analyze}}
    response = requests.post(url, headers=headers, json=payload, timeout=30)
    if response.status_code == 400:
        return invalid_result

    data = json.loads(response.text)
    emotions = data["emotionPredictions"][0]["emotion"]
    scores = {name: emotions[name] for name in names}
    scores["dominant_emotion"] = max(scores, key=scores.get)
    return scores
