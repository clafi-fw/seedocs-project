# Diagnostic

The words that do not fit above a declaration.

## Options

**The build controls `enabled`.** Diagnostics are off by default. Enable them with
`-p:ClaFiDiagnostic=true` in MSBuild or `-DCLAFI_DIAGNOSTIC=ON` in CMake. The diagnostic window
includes the FPS page, which selects FpsChart and Grids. An application can select FpsChart
alone to use the chart and benchmark.

**Release settings take precedence.** Use `-p:ClaFiNoDiagnostic=true` in MSBuild or
`-DCLAFI_NO_DIAGNOSTIC=ON` in CMake to force diagnostics off.

Set individual options in `Options::Stated`. When diagnostics are off, the option functions
return false or `ApiErrors::Ignore`.

## logThemeTransitions

Enable `Options::Stated::LogThemeTransitions` in a diagnostic build to log theme transition
frames. Each pair gives the interval between frames and the time spent painting the visible
forms, both in milliseconds.

## diagnosticLog

Writes a numbered line to the Output page of the diagnostic window and to the debugger's output.
Lines are dropped while the pointer is over the page, which then reads Stopped.

**The diagnostic window** holds the Output and FPS pages, with an Always on top check beside the
tabs where the platform can keep a window on top. The application builds it at startup and shows
it if the config says it was up. Show diagnostic in the application menu shows it, and its close
button hides it.

## createDiagnosticLogConfigSchema

The `Diagnostic` section, which ApplicationBase adds to every application's schema:

- `Visible` - whether the window was up.
- `Tab` - the page it was on, `Output` or `FPS`. Any other value reads as Output.

The window's placement is kept under `Diagnostic` in the Forms section, as the main form's is.

**Both are in every build**, with Diagnostic::Options::enabled off as well, so a config file reads
the same whichever build wrote it.

## storeDiagnosticLogState

Called by ApplicationBase::saveConfig. It writes `Tab` as well - see
createDiagnosticLogConfigSchema.

**The placement is written here while the window is up**: a form writes its placement when it
hides, and a window that is up would otherwise be saved where it last hid.

## FrameExtent

- `Whole` - counts toward the rate and states a paint time.
- `Partial` - counts toward the rate only. What a part cost says nothing about the whole.

## FpsPage

It shows the window's facts and what its frames cost - paint time, draw rate, frame rate and CPU
share - each against its extremes. A chart shows the rate over the last two seconds.

**The page drives its target.** While it shows, the window under the pointer is asked for a whole
frame whenever the thread is idle, and each paint is timed. This spends a core.

- A moving pointer holds the drive off, and the paints it causes are then what is counted.
- A paint covering under 80% of the window counts toward the rate only - see FrameExtent.
- The target is read off the pointer on every tick. Another window starts the measurement over.
- Over this page's own window, or over no framework window, nothing is driven and the readings
  stay.

**The Backend row is the application's**, the same for every window, so it shows before anything
is measured.

## FpsChart

**Two curves**: the filled area is the rate frames arrived at, the line over it the rate the
drawing alone would allow. They meet when the drawing limits the rate. They part when something
after the drawing does - the rest of the form, the copy to the screen, or the display server's
pace.

**The chart reads its benchmark and never runs it.** Whoever runs the benchmark repaints the chart.

**Colors** are the theme's accent for the curve and spot for the field, read at each paint, and the
readings are in the theme's ink. A chart over something with a palette of its own states them at
full strength - ChartFieldColor, ChartSeriesColor and ChartAxisColor, or setColors. The chart sets
the alpha of the field and the curve either way; the readings take the axis color as it is stated.

## SampleStatistics

`addSample()` updates the count, mean, minimum, maximum and last value. The individual samples
are discarded. Call `reset()` to clear the statistics.

**Check `sampleCount()` before displaying a reading.** Before the first sample, `lastValue()`
and `minValue()` return `k_maxFloat`, `maxValue()` returns -1 and `averageValue()` returns zero.

## CpuUsage

Call `start()` to establish a baseline. `sampleIfDue(now)` returns true when it adds a sample,
at most once a second. Each sample measures process CPU time divided by elapsed time, expressed
as a percentage of one core. Multiple threads can use more than 100%.

`usageStatistics()` covers all samples since `start()`. `recentAveragePercent()` averages
the last ten available samples and returns an empty optional before the first sample.

## FpsBucket

Each bucket spans 10 ms from its first frame. `averageFrameIntervalMs()` uses all measured
frames. `averagePaintTimeMs()` uses only whole frames. Each average is zero when its count
is zero.

## FpsBenchmark

Use `measureFrame()` to time a callback that paints a whole frame. Use `recordFrame()` when
the caller supplies the start and finish times. Pass `FrameExtent::Partial` for a partial
repaint.

**The first frame establishes the timing baseline.** It contributes no interval or paint
time. Call `breakFrameSequence()` before a pause to start a new sequence on the next frame.

- `reset()` clears the frame statistics and keeps the buckets and timing baseline.
- `restart()` also clears the buckets and timing baseline.
- `resetCpuUsage()` resets CPU sampling independently.

## recentFrameSummary

`FpsBenchmark::recentFrameSummary(span, now)` returns a `FrameSummary` for the buckets that
started within the requested span. Its `fps` is `frameCount` divided by the span in seconds,
or zero for a nonpositive span. Only the `wholeFrameCount` whole frames contribute to
`averagePaintTimeMs`.
