BUILD THE OPTIMIZED APK ON GITHUB (free)
1. Create a new repository on github.com.
2. Add file > Upload files: upload index.html and build-apk.yml, then Commit.
3. Make sure .github/workflows/build-apk.yml is present (or copy build-apk.yml there).
4. Open the Actions tab and wait for "Build APK" to turn green.
5. Open that run, download "RacerStrikeBack-APKs", unzip it, and install either:
   - app-release.apk (Optimized, R8 minified & shrunk, high performance)
   - app-debug.apk (Debug version)

WHAT'S IMPROVED IN THIS APK BUILD:
- **Optimized Release Build (R8 Minification & Resource Shrinking)**: Smaller APK size and faster execution.
- **Immersive Full-Screen Sticky Mode**: Automatically hides system navigation bars and status bars so touch controls are never blocked.
- **Hardware Acceleration & Configuration Robustness**: Handles screen rotation, config changes, and sensor landscape orientation seamlessly.
- **Faster GitHub Actions Caching**: Caches Node modules and Gradle dependencies for faster build times.
