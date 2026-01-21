# TECHNICAL ANALYSIS REPORT: THREE-BODY MILITARY HIERARCHY AGENT

## SYSTEM OVERVIEW

Python-based AI agent system for Windows desktop automation utilizing three-tier hierarchical architecture (Strategist → Tactician → Executor). Communicates with Qwen3-VL-4B model via LM Studio OpenAI API endpoint. Implements custom memory mechanism, dynamic agent spawning, and phase-based execution control.

## ARCHITECTURE

### Three-Body Hierarchy

**STRATEGIST (General)**
- Invoked: Once at mission start
- Input: User mission + initial screenshot
- Output: Strategic doctrine (6-section structured plan)
- Produces: Mission phases, execution options, risk analysis, commander directives

**TACTICIAN (Field Commander)**
- Invoked: Turn 1, every N turns (configurable interval), or on loop detection
- Input: Current state + screenshot + doctrine
- Output: Executor configuration via tool calls
- Tools: spawn_executor_prompt, update_phase_tools
- Manages: Phase transitions, tool subset allocation, execution oversight

**EXECUTOR (Operative)**
- Invoked: Every turn after initialization
- Input: Current screenshot + history context + phase-specific prompt
- Output: Single atomic action via tool call
- Tools: 9 action primitives (click, type, drag, scroll, etc.)
- Constraint: Exactly one action per turn

### Phase System

**Phase Normalization**
- RECONNAISSANCE: Initial state observation, minimal toolset
- EXECUTION: Primary task operations, full toolset (excluding report_completion)
- VERIFICATION: Success confirmation, includes report_completion tool

**Phase Flow Control**
- Tactician spawns new executor prompt on phase transition
- Tool availability updated via update_phase_tools
- Floor enforcement: MIN_TOOLS_FOR_PHASE prevents tool starvation
- Default fallback: DEFAULT_TOOLS_BY_PHASE provides baseline toolsets

**Stagnation Detection**
- RECONNAISSANCE: >15 turns triggers forced transition to EXECUTION
- EXECUTION: >25 turns triggers forced transition to next phase
- VERIFICATION: >15 turns triggers forced completion
- Injected as context directive in history text

## MEMORY MECHANISM

### State Container: AgentState Class

**Core State**
```
- task: str (mission description)
- screenshot: bytes (current PNG)
- screen_dims: Tuple[int, int]
- turn: int (iteration counter)
- history: List[Dict] (recent actions, max 10 items)
- full_archive: List[Dict] (complete action log, optional)
```

**Hierarchy State**
```
- strategist_doctrine: str (strategic plan output)
- tactician_prompt: str (field commander system prompt)
- current_executor_prompt: str (operative system prompt)
- current_phase: str (normalized phase name)
- current_tool_names: List[str] (available tool identifiers)
```

**Loop Recovery State**
```
- last_recovery_turn: int
- last_recovery_reason: str
```

### Memory Operations

**History Pruning**
- Function: prune_history()
- Mechanism: Keeps last MAX_HISTORY_ITEMS (10) entries
- Trigger: After each action execution
- Purpose: Prevent token budget overflow

**Context Building**
- Function: build_history_text()
- Components: Mission, doctrine excerpt (400 chars), current phase, turn counter, last 8 actions, loop warnings, stagnation directives
- Format: Compact text with T{turn}: {tool}({target}) → {outcome}

**Loop Detection**
- Function: detect_terminal_loop()
- Signature: (tool_name, position_rounded, label)
- Threshold: 3 identical actions in last 5 turns
- Action: Injects warning into context, triggers recovery

## AGENT SELF-CREATION

### Executor Spawning Mechanism

**Tactician Tool: spawn_executor_prompt**
```python
{
    "name": "spawn_executor_prompt",
    "parameters": {
        "prompt": str,      # 200-400 word system prompt
        "phase": str,       # Phase identifier
        "rationale": str    # 50-100 word justification
    }
}
```

**Application Flow**
1. Tactician analyzes screenshot + history
2. Detects phase transition requirement
3. Outputs spawn_executor_prompt tool call
4. System updates state.current_executor_prompt
5. Next executor invocation uses new prompt

**Atomicity Enforcement**
- Tactician must output both spawn_executor_prompt AND update_phase_tools
- Auto-heal: If only prompt spawned, system fills tools from phase defaults
- Prevents: Stale tool configurations

### Tool Configuration

**Tactician Tool: update_phase_tools**
```python
{
    "name": "update_phase_tools",
    "parameters": {
        "tool_names": List[str],  # Tool identifiers
        "rationale": str
    }
}
```

**Tool Registry Resolution**
- TOOL_REGISTRY: Maps tool names to full OpenAI function definitions
- state.get_executor_tools(): Filters EXECUTOR_TOOLS by current_tool_names
- Floor application: apply_tool_floor() merges with MIN_TOOLS_FOR_PHASE

## PHASE CREATION

### Dynamic Phase Instantiation

**Phase Transition Trigger Points**
1. Visual evidence analysis by Tactician
2. Turn-based intervals (TACTICIAN_INTERVAL = 5)
3. Loop detection events
4. Stagnation directives (injected context)

**Transition Mechanism**
```python
invoke_tactician(state) -> (executor_prompt, phase_name, tool_names)
state.apply_executor_updates(prompt, phase, tool_names)
```

**Phase Variants**
- Base phases: RECONNAISSANCE, EXECUTION, VERIFICATION
- Sub-phases: EXECUTION_NOTEPAD, EXECUTION_PAINT (normalized to EXECUTION)
- Normalized via normalize_phase() for floor/default lookups

### Phase-Specific Behavior

**Tool Allocation**
```python
DEFAULT_TOOLS_BY_PHASE = {
    "RECONNAISSANCE": [6 tools, navigation-focused],
    "EXECUTION": [8 tools, full interaction],
    "VERIFICATION": [9 tools, includes report_completion]
}

MIN_TOOLS_FOR_PHASE = {
    "RECONNAISSANCE": [4 core tools],
    "EXECUTION": [5 tools, includes drag],
    "VERIFICATION": [6 tools, includes report_completion]
}
```

**Prompt Injection**
- Strategist output embedded in Tactician prompt via TACTICIAN_PROMPT_TEMPLATE.format()
- Executor receives EXECUTOR_BASE_POLICY + current_executor_prompt
- Context history includes phase-specific warnings

## CODE ORGANIZATION

### Low-Level Constants/Functions (Extraction Target: File 1)

**Windows API Definitions**
- Lines 50-150: ctypes structures (POINT, CURSORINFO, ICONINFO, BITMAPINFOHEADER, INPUT structures)
- Lines 150-180: API function prototypes (user32, gdi32)
- Lines 183-220: Windows primitives (init_dpi, get_screen_size, capture_png, draw_cursor)

**Input/Output Primitives**
- Lines 220-280: Hardware control (move_mouse, click, double_click, right_click, drag, scroll_action, type_text, press_key)
- Lines 45-50: VK_MAP (virtual key code mappings)
- Lines 40-45: Win32 constants (DPI_AWARENESS, SRCCOPY, etc.)

**Image Processing**
- Lines 190-210: PNG encoding (png_pack, rgb_to_png)
- Lines 210-250: Screenshot capture with StretchBlt/DIB section

**Configuration Constants**
- Lines 15-50: System config (LMSTUDIO_ENDPOINT, MODEL, TIMEOUTS, IMAGE_W/H, LOOP_IMAGE_W/H)
- Lines 35-40: Timing constants (TIMING_CURSOR_SETTLE, TIMING_UI_RENDER, etc.)
- Lines 40-45: Feature flags (ENABLE_LOOP_RECOVERY, ENABLE_FULL_ARCHIVE)

### Dynamic Logic (Extraction Target: File 2)

**Agent State Management**
- Lines 400-470: AgentState class (hierarchy state, memory, update methods)
- Lines 470-490: Tool floor/default logic (apply_tool_floor, ensure_tools_for_phase)

**Memory/Context**
- Lines 490-550: build_history_text() with stagnation injection
- Lines 550-580: detect_terminal_loop(), prune_history()
- Lines 580-620: loop_recovery_action()

**Persona Invocations**
- Lines 620-680: invoke_strategist()
- Lines 680-750: invoke_tactician() (tool call parsing, atomicity enforcement)
- Lines 750-810: invoke_executor()

**Tool Execution**
- Lines 620-700: execute_tool_action() (coordinate normalization, hardware calls)

**Main Loop**
- Lines 810-920: run_agent() (turn logic, tactician/executor coordination, completion check)
- Lines 920-1000: main() (initialization, strategist call, state setup)

**Persona Definitions**
- Lines 280-350: Prompt templates (STRATEGIST_PROMPT, TACTICIAN_PROMPT_TEMPLATE, EXECUTOR_FALLBACK_PROMPT, EXECUTOR_BASE_POLICY)
- Lines 350-400: Tool definitions (TACTICIAN_TOOLS, EXECUTOR_TOOLS, TOOL_REGISTRY)

## CRITICAL DEPENDENCIES

### Phase-Tool Coupling
- normalize_phase() MUST process phase names before floor/default lookups
- MIN_TOOLS_FOR_PHASE enforces recovery paths (press_key, type_text)
- report_completion ONLY available in VERIFICATION phase

### Tactician Atomicity
- spawn_executor_prompt and update_phase_tools must occur together
- Auto-heal on Turn 1 prevents empty tool configurations
- Fallback to EXECUTOR_FALLBACK_PROMPT if no tactician output

### Loop Prevention
- detect_terminal_loop() checks BEFORE screenshot capture
- Recovery uses low-res capture (LOOP_IMAGE_W/H) for speed
- Cooldown (LOOP_RECOVERY_COOLDOWN_TURNS = 3) prevents spam
- Recovery actions: ESC, mouse jiggle, Start click, Win key

### Coordinate System
- Normalized 0-1000 scale in tool parameters
- norm_to_px() converts to physical pixels with screen dimensions
- All click/drag tools use this transformation

## CONFIGURATION PARAMETERS

```
TACTICIAN_INTERVAL = 5              # Oversight frequency
JUSTIFICATION_MIN_CHARS = 30        # Minimum reasoning length
LOOP_DETECTION_THRESHOLD = 3        # Identical action count
MAX_HISTORY_ITEMS = 10              # Context window size
MAX_STEPS = 300                     # Hard iteration limit
LMSTUDIO_MAX_TOKENS = 1024          # Model response limit
AGENT_IMAGE_W/H = 1536x864          # Normal capture resolution
LOOP_IMAGE_W/H = 512x288            # Recovery capture resolution
TIMING_TURN_DELAY = 3.5             # Inter-turn pause
TIMING_UI_RENDER = 2.5              # Post-action UI settle
```

## EXECUTION FLOW

1. main() captures initial screenshot
2. invoke_strategist() produces doctrine
3. Tactician prompt built from doctrine template
4. AgentState initialized with strategist output
5. run_agent() enters turn loop:
   - Turn N % TACTICIAN_INTERVAL == 0: invoke_tactician()
   - Tactician may spawn new executor prompt + tools
   - invoke_executor() generates single action
   - execute_tool_action() performs hardware interaction
   - Screenshot captured, history updated, pruned
   - Loop detection checks signature repetition
   - Recovery triggered if threshold exceeded
6. Completion via report_completion tool or MAX_STEPS

## MEMORY CONSTRAINTS

- History pruned to 10 items per turn
- Doctrine excerpt limited to 400 chars in context
- Model max_tokens = 1024 (response budget)
- Justification minimum 30 chars (enforced by JUSTIFICATION_MIN_CHARS)
- Loop signature: (tool, position_1decimal, label)

## SPECIAL MECHANISMS

### Stagnation Injection
- Injected into build_history_text() as context directives
- Triggers at turn thresholds (15/25/15 for phases)
- Forces tactician to transition via explicit instructions
- Prevents infinite phase loops

### Auto-Heal Mechanisms
- Turn 1: If tactician fails, use EXECUTOR_FALLBACK_PROMPT
- Tool omission: Auto-fill from phase defaults
- Empty tool list: Apply ensure_tools_for_phase()

### Temperature Adjustment
- Normal: LMSTUDIO_TEMPERATURE = 0.5
- Loop detected: temperature * 1.5 = 0.75 (exploration boost)

## FILE EXTRACTION PLAN

**File 1: windows_api_primitives.py**
- All ctypes structures and API prototypes
- VK_MAP, Win32 constants
- init_dpi, get_screen_size, capture_png, draw_cursor
- move_mouse, click variants, drag, scroll, type_text, press_key
- png_pack, rgb_to_png
- Configuration constants (LMSTUDIO_*, TIMING_*, AGENT_IMAGE_*)

**File 2: agent_hierarchy.py**
- Persona prompt templates
- Tool definitions (TACTICIAN_TOOLS, EXECUTOR_TOOLS, TOOL_REGISTRY)
- AgentState class
- Phase normalization and tool floor logic
- Memory functions (build_history_text, detect_terminal_loop, prune_history)
- Loop recovery action
- Persona invocation functions
- Tool execution dispatcher
- run_agent, main

## IDENTIFIED ISSUES

1. Commented stagnation logic (lines 530-550) duplicates active logic (lines 552-590)
2. Multiple escape mechanisms (ESC, Ctrl+Esc, Win key) may conflict
3. Recovery click on Start may toggle rather than open (use Ctrl+Esc only)
4. No validation that spawn_executor_prompt output is parseable
5. Temperature boost during loops may destabilize coordinate precision
6. Full archive enabled by default (memory overhead for long missions)

## SYSTEM DEPENDENCIES

- Python 3.12.10
- Windows 11 (user32.dll, gdi32.dll)
- LM Studio 0.3.39 with OpenAI-compatible endpoint
- Qwen3-VL-4B model (stateless invocations)

END REPORT
