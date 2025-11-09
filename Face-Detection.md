# Face Detection

## Create the processor

```kotlin
val detector = FaceDetection.getInstance()
```

### Tips
- **Formats:** Restricting formats reduces work per frame and speeds up detection.
- **Lifecycle:** Reuse a single `FaceDetection` instance rather than creating one per frame.

## Process frames (common code)

```kotlin
val result = detector.processImageFrame(frame)
result.onSuccess {
    platformImage.close()
    println("result: $it")
}.onFailure {
    platformImage.close()
    println("error: $it")
}
```
