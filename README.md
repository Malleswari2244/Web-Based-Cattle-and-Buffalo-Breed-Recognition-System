# Cattle and Buffalo Breed Recognition System (Java)

A web app that identifies a cattle or buffalo breed from a photo.

- **Java 17** backend using only the JDK's built-in HTTP server (no web framework)
- **MobileNetV2** classifier, exported to ONNX and run with ONNX Runtime
- **Geospatial contextual refinement**: reweights predictions by how common each breed is in the user's region
- **Confidence-based Learning Lab**: low-confidence results ask the user for the correct breed and store it in **SQLite**
- Upload page included; REST API for other clients

## Project layout

```
src/main/java/com/breed/
  Main.java                 entry point and configuration
  WebServer.java            HTTP API and upload page
  ImagePreprocessor.java    resize to 224x224, normalize to [-1, 1]
  BreedClassifier.java      model interface
  OnnxBreedClassifier.java  MobileNetV2 inference (ONNX Runtime)
  MockClassifier.java       demo mode when no model file exists
  Refiner.java              geospatial + confidence refinement
  FeedbackStore.java        Learning Lab storage (SQLite)
src/main/resources/
  labels.txt                the breed names, in training order
  geo_priors.csv            region,breed,weight table (example values, replace with yours)
  index.html                upload page
tools/train_and_export.py   train MobileNetV2 and export models/breed_mobilenetv2.onnx
```

## Run it

Requires JDK 17+ and Maven.

```bash
mvn package
java -jar target/breed-recognition-1.0.0.jar
```

Open http://localhost:8080.

Without a model file the app runs in **demo mode**: the pipeline works end to end, but predictions are not real.

## Use your trained model

1. Put your images in `dataset/train/<Breed>/` and `dataset/val/<Breed>/`, with folder names matching `labels.txt`.
2. Edit `labels.txt` to your 10 breeds and `geo_priors.csv` to your region data.
3. `pip install tensorflow tf2onnx`, then `python tools/train_and_export.py`.
4. Restart the Java app. It loads `models/breed_mobilenetv2.onnx` automatically.

## API

```bash
# Predict (image as the raw request body; region is optional)
curl -X POST --data-binary @cow.jpg "http://localhost:8080/predict?region=Gujarat"

# Learning Lab correction
curl -X POST "http://localhost:8080/feedback?predicted=Gir&confidence=0.41&label=Sahiwal&region=Gujarat"
```

## Configuration (environment variables)

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORT` | 8080 | HTTP port |
| `MODEL_PATH` | models/breed_mobilenetv2.onnx | ONNX model file |
| `DB_PATH` | feedback.db | SQLite file for Learning Lab feedback |
| `CONFIDENCE_THRESHOLD` | 0.60 | below this, the Learning Lab prompt appears |
