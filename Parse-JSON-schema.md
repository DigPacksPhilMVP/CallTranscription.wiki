`{
    "type": "object",
    "properties": {
        "source": {
            "type": "string"
        },
        "timestamp": {
            "type": "string"
        },
        "durationInTicks": {
            "type": "integer"
        },
        "duration": {
            "type": "string"
        },
        "combinedRecognizedPhrases": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "channel": {
                        "type": "integer"
                    },
                    "lexical": {
                        "type": "string"
                    },
                    "itn": {
                        "type": "string"
                    },
                    "maskedITN": {
                        "type": "string"
                    },
                    "display": {
                        "type": "string"
                    }
                },
                "required": [
                    "channel",
                    "lexical",
                    "itn",
                    "display"
                ]
            }
        },
        "recognizedPhrases": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "recognitionStatus": {
                        "type": "string"
                    },
                    "channel": {
                        "type": "integer"
                    },
                    "speaker": {
                        "type": "integer"
                    },
                    "offset": {
                        "type": "string"
                    },
                    "duration": {
                        "type": "string"
                    },
                    "offsetInTicks": {
                        "type": "integer"
                    },
                    "durationInTicks": {
                        "type": "integer"
                    },
                    "nBest": {
                        "type": "array",
                        "items": {
                            "type": "object",
                            "properties": {
                                "confidence": {
                                    "type": "number"
                                },
                                "lexical": {
                                    "type": "string"
                                },
                                "itn": {
                                    "type": "string"
                                },
                                "maskedITN": {
                                    "type": "string"
                                },
                                "display": {
                                    "type": "string"
                                },
                                "words": {
                                    "type": "array",
                                    "items": {
                                        "type": "object",
                                        "properties": {
                                            "word": {
                                                "type": "string"
                                            },
                                            "offset": {
                                                "type": "string"
                                            },
                                            "duration": {
                                                "type": "string"
                                            },
                                            "offsetInTicks": {
                                                "type": "integer"
                                            },
                                            "durationInTicks": {
                                                "type": "integer"
                                            },
                                            "confidence": {
                                                "type": "number"
                                            }
                                        },
                                        "required": []
                                    }
                                }
                            },
                            "required": [
                                "confidence",
                                "lexical",
                                "itn",
                                "display"
                            ]
                        }
                    }
                },
                "required": [
                    "channel",
                    "offset",
                    "duration",
                    "offsetInTicks",
                    "durationInTicks",
                    "nBest"
                ]
            }
        }
    }
}`