# swiftui-charts-performance

A reproduction and investigation of performance problems in Apple's SwiftUI **Charts** framework when working with non-trivial data sets.

## The problems

SwiftUI Charts looks great in screenshots and works well for small, static data, but two common interactions fall apart as soon as the data set grows past a few hundred points:

### 1. Adding or changing data is slow to update

Mutating the underlying data — appending new points, replacing the series, or updating individual values — causes the chart to re-render in a way that does not scale with the size of the change. Even small updates to a large series produce visible lag, dropped frames, and a UI that feels sticky. There is no obvious API to tell the chart "only this changed," so every update appears to walk the full data set and rebuild the entire scene.

Symptoms:
- Streaming or incrementally appending points causes per-update stalls instead of a smooth feed.
- Replacing one data set with another (e.g. switching time ranges or filters) blocks the main thread long enough to be noticeable.
- The cost grows with the *total* number of points, not the number that actually changed.

### 2. Zooming is very slow to update

Driving the chart's visible domain from a gesture (pinch / drag to zoom or pan) updates at far below interactive frame rates once the series gets large. The chart re-evaluates and re-lays out on every domain change, so a continuous gesture produces a continuous stall.

Symptoms:
- Pinch-to-zoom lags behind the fingers.
- Pan/scroll through a long time series stutters instead of tracking smoothly.
- CPU spikes on the main thread for the duration of the gesture.
- Lowering the data density (downsampling) is currently the only reliable workaround, but it defeats the point of having the detail in the first place.

## Why this repo exists

The goal is to:

1. **Reproduce** both problems with minimal, self-contained SwiftUI examples.
2. **Measure** them with Instruments (Time Profiler, SwiftUI, Animation Hitches) so the cost is concrete rather than anecdotal.
3. **Explore workarounds** — downsampling, chunked updates, `drawingGroup()`, custom `Canvas`-based renderers, manually clipping the visible window before handing data to `Chart`, etc.
4. **Compare** SwiftUI Charts against a hand-rolled `Canvas` / Metal renderer on the same data, so the gap is quantified.

## Status

Early. The repository currently contains this README; reproduction projects and measurements will be added here.

## Environment

- Xcode (latest)
- iOS / macOS targets using Swift 6
- Apple's `Charts` framework (SwiftUI), not third-party charting libraries

## Contributing / discussion

If you've hit the same issues and have a clean reproduction, a measurement, or a workaround worth comparing, issues and PRs are welcome.
