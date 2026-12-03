# WhyCremisi Pro: Threading Stability & Advanced Validation

This plan addresses technical debt in the `OscBridge` threading model and implements the advanced testing protocols defined in the `Antigravity-Research` folder.

## User Review Required

> [!IMPORTANT]
> I am fixing a potential crash in the C++ `OscBridge` that occurs when restarting the bridge (e.g., changing OSC ports). This involves properly joining the asynchronous AI processing thread.

> [!NOTE]
> I will be updating the integration test suite to include latency measurements. This will allow us to track performance against the "Pro" targets (e.g., AI Latency < 50ms).

## Proposed Changes

### 🛠️ C++ Engine: Threading Stability

#### [MODIFY] OscBridge.cpp
- Update `OscBridge::stop()` to join `aiThread` if it's joinable.
- Ensure `aiProcessing` is reset correctly.
- Add a guard in the destructor to ensure `stop()` is called (it already is, but we'll reinforce it).

---

### 🧪 Testing: Advanced Integration Suite

#### [MODIFY] pro_integration_test.py
- **Latency Benchmarking**: Measure and log "Time to First Byte" and "Total Response Time" for AI prompts.
- **Concurrency Validation**: Trigger DAW transport commands while an AI prompt is in "thinking" state to verify non-blocking behavior.
- **Mock Stress**: Add a test case for rapid-fire configuration updates.

---

### 📂 Research: Protocol Validation

#### [MODIFY] PRO-VALIDATION-LOG.md
- Update "AI Comm Latency" and "CPU Usage" targets with real data from the tests.
- Mark `Test P-001` as COMPLETED once the threading fix is verified.

## Verification Plan

### Automated Tests
1. **Mock Server**: Run `python3 tests/mock_websocket_server.py` in the background.
2. **Integration Suite**: Run `python3 tests/pro_integration_test.py`.
3. **C++ Audit**: Verify the `OscBridge` logic by simulating a port change in the code (manually or via test).

### Manual Verification
- Observe the React UI in the browser while running the stress tests to ensure no UI lag or connection drops.
