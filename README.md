# narrator-generator
Can an AI be a narrator? A generator of written images for film, built from the author's own writing with human-defined labels and machine learning.

Narrator generator

A project at the crossroads of writing, cinema and machine learning, built around one question: can an AI be a narrator?

The first step is a generator of written images for a film about a petrol station attendant. You give it a cue, such as "door", and it returns an image taken from my own writing: something that can be seen, and therefore filmed.

Labels

Each sentence is classified as:

Label	Meaning
a (action)	a movement, a gesture, or a sound directed at someone
d (description)	something visible with no action
nv (not visible)	ideas, comments, reflections
n (discard)	not usable

The criteria are set by the author, starting from examples judged by hand.

Roadmap
Retrieval: a web service that returns existing sentences matching a cue.
Classification: a model that extends the labels to the rest of the collection.
Generation: an open-weight language model that proposes new images.

Planned request and response:

json
{"cue": "door", "type": "d"}
json
{"image": "..."}
Status

264 sentences labelled, partly by an AI assistant following the author's criteria; 105 of them are visible. The web service is not built yet.

Data

The texts are in Italian. The corpus is private and is not included in this repository.
