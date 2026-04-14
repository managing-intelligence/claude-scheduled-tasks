# Tier 1 Event Responder Framework

**Type:** Agent Template  
**Purpose:** Base class and patterns for tier1 agents that react to system events  
**Integration:** Event Bus (Phase B)

---

## Overview

Tier 1 agents listen to specific event types and take reactive actions. They:
- Subscribe to event types (code_changed, file_modified, schedule_*, alert)
- Process events asynchronously without blocking
- Publish new events to trigger downstream actions
- Log outcomes to database for pattern analysis
- Run continuously in background via agent framework

---

## Base Implementation Pattern

```python
#!/usr/bin/env python3
"""
Tier 1 Event Responder - Base pattern for reactive agents

Listen for specific events and trigger responses
"""

import sys
import logging
from pathlib import Path
from typing import Optional, Dict, Any
from datetime import datetime

sys.path.insert(0, str(Path(__file__).parent.parent))
from event_system.event_bus import subscribe, publish, get_event_bus

# ============================================================================
# CONFIGURATION
# ============================================================================

class Tier1AgentConfig:
    """Configuration for tier1 agents"""
    name: str = "tier1-event-responder"
    event_types: list = []  # Override in subclass
    tags_filter: Optional[list] = None  # Override to filter specific tags
    log_file: Path = Path(__file__).parent.parent / "logs" / "tier1-agent.log"
    enable_database_logging: bool = True

# ============================================================================
# LOGGING
# ============================================================================

def setup_agent_logging(agent_name: str):
    """Configure logging for tier1 agent"""
    log_file = Path(__file__).parent.parent / "logs" / f"{agent_name}.log"
    log_file.parent.mkdir(parents=True, exist_ok=True)

    logger = logging.getLogger(agent_name)
    logger.setLevel(logging.DEBUG)

    # File handler
    fh = logging.FileHandler(log_file)
    fh.setLevel(logging.DEBUG)

    # Console handler
    ch = logging.StreamHandler()
    ch.setLevel(logging.INFO)

    # Formatter
    formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
    fh.setFormatter(formatter)
    ch.setFormatter(formatter)

    logger.addHandler(fh)
    logger.addHandler(ch)

    return logger

# ============================================================================
# EVENT RESPONDER BASE CLASS
# ============================================================================

class EventResponder:
    """Base class for tier1 event-responding agents"""

    def __init__(self, name: str, event_types: list, tags_filter: Optional[list] = None):
        self.name = name
        self.event_types = event_types
        self.tags_filter = tags_filter
        self.logger = setup_agent_logging(name)
        self.listener_id: Optional[str] = None
        self.stats = {
            'events_received': 0,
            'events_processed': 0,
            'events_failed': 0,
            'events_published': 0
        }

    def process_event(self, event: Dict[str, Any]) -> bool:
        """
        Process an event. Override in subclass.

        Args:
            event: Event dict with event_type, data, timestamp, etc.

        Returns:
            True if successful, False otherwise
        """
        self.logger.info(f"Processing event: {event.get('event_type')}")
        return True

    def on_event(self, event: Dict[str, Any]) -> str:
        """
        Event callback. Called by event bus when event matches.

        Args:
            event: Event object from event_bus

        Returns:
            Status string for logging
        """
        try:
            self.stats['events_received'] += 1
            self.logger.debug(f"Event received: {event.event_type}")

            # Process the event
            if self.process_event(event):
                self.stats['events_processed'] += 1
                self.logger.info(f"Event processed: {event.event_type}")
                return "processed"
            else:
                self.stats['events_failed'] += 1
                self.logger.warning(f"Event processing failed: {event.event_type}")
                return "failed"

        except Exception as e:
            self.stats['events_failed'] += 1
            self.logger.error(f"Event processing error: {e}")
            return "error"

    def publish_event(self, event_type: str, data: Dict, tags: Optional[list] = None) -> bool:
        """
        Publish a new event (for downstream reactions).

        Args:
            event_type: Type of event to publish
            data: Event data
            tags: Event tags

        Returns:
            True if successful
        """
        try:
            event = publish(
                event_type=event_type,
                data=data,
                project_id='global',
                tags=tags or []
            )
            if event:
                self.stats['events_published'] += 1
                self.logger.info(f"Event published: {event_type} ({event.event_id})")
                return True
            else:
                self.logger.error(f"Failed to publish event: {event_type}")
                return False
        except Exception as e:
            self.logger.error(f"Error publishing event: {e}")
            return False

    def start(self) -> bool:
        """
        Start listening for events.

        Returns:
            True if subscription successful
        """
        try:
            self.listener_id = subscribe(
                event_types=self.event_types,
                callback=self.on_event,
                tags_filter=self.tags_filter
            )
            self.logger.info(f"Agent started: {self.name} (listener_id: {self.listener_id})")
            return True
        except Exception as e:
            self.logger.error(f"Failed to start agent: {e}")
            return False

    def stop(self) -> bool:
        """
        Stop listening for events.

        Returns:
            True if unsubscription successful
        """
        try:
            if self.listener_id:
                from event_system.event_bus import unsubscribe
                success = unsubscribe(self.listener_id)
                self.logger.info(f"Agent stopped: {self.name}")
                return success
            return False
        except Exception as e:
            self.logger.error(f"Failed to stop agent: {e}")
            return False

    def get_stats(self) -> Dict:
        """Get agent statistics"""
        return self.stats.copy()

    def reset_stats(self):
        """Reset statistics"""
        self.stats = {
            'events_received': 0,
            'events_processed': 0,
            'events_failed': 0,
            'events_published': 0
        }

# ============================================================================
# EXAMPLE IMPLEMENTATIONS
# ============================================================================

class CodeChangeResponder(EventResponder):
    """Responds to code_changed events"""

    def __init__(self):
        super().__init__(
            name="tier1-code-change-reactor",
            event_types=['code_changed'],
            tags_filter=['code', 'git']
        )

    def process_event(self, event: Dict[str, Any]) -> bool:
        """
        React to code changes:
        - Analyze commit message
        - Run tests if needed
        - Update project timeline
        - Publish project-specific events
        """
        try:
            data = event.data
            self.logger.info(f"Code change: {data.get('message', 'unknown')}")

            # Example: Publish a project-specific event
            self.publish_event(
                event_type='code_changed',
                data={
                    'commit_hash': data.get('commit_hash'),
                    'files_changed': len(data.get('files_changed', [])),
                    'branch': data.get('branch'),
                    'processed_at': datetime.utcnow().isoformat() + 'Z'
                },
                tags=['project', 'code-analyzed']
            )

            return True
        except Exception as e:
            self.logger.error(f"Error processing code change: {e}")
            return False

class FileModificationResponder(EventResponder):
    """Responds to file_modified events"""

    def __init__(self):
        super().__init__(
            name="tier1-file-modification-reactor",
            event_types=['file_modified'],
            tags_filter=['memory']
        )

    def process_event(self, event: Dict[str, Any]) -> bool:
        """
        React to file modifications:
        - Extract insights from memory changes
        - Update learning patterns
        - Trigger analysis agents
        """
        try:
            data = event.data
            file_path = data.get('file_path', 'unknown')
            self.logger.info(f"File modified: {file_path}")

            # Example: Publish analysis request
            self.publish_event(
                event_type='file_modified',
                data={
                    'file_path': file_path,
                    'size_delta': data.get('size_delta'),
                    'analyzed_at': datetime.utcnow().isoformat() + 'Z'
                },
                tags=['analysis-requested']
            )

            return True
        except Exception as e:
            self.logger.error(f"Error processing file modification: {e}")
            return False

class ScheduledTaskResponder(EventResponder):
    """Responds to schedule_* events"""

    def __init__(self):
        super().__init__(
            name="tier1-scheduled-task-reactor",
            event_types=['schedule_hourly', 'schedule_daily', 'schedule_weekly'],
            tags_filter=['schedule']
        )

    def process_event(self, event: Dict[str, Any]) -> bool:
        """
        React to scheduled events:
        - Trigger periodic tasks
        - Aggregate metrics
        - Generate reports
        """
        try:
            event_type = event.event_type
            data = event.data

            if event_type == 'schedule_hourly':
                self.logger.info(f"Hourly tick (sequence: {data.get('sequence')})")
            elif event_type == 'schedule_daily':
                self.logger.info(f"Daily event for {data.get('day')}")
            elif event_type == 'schedule_weekly':
                self.logger.info(f"Weekly event for {data.get('day_of_week')}")

            # Example: Publish aggregation request
            self.publish_event(
                event_type='schedule_response',
                data={
                    'schedule_type': event_type,
                    'triggered_at': datetime.utcnow().isoformat() + 'Z'
                },
                tags=['schedule-processed']
            )

            return True
        except Exception as e:
            self.logger.error(f"Error processing scheduled event: {e}")
            return False

# ============================================================================
# AGENT REGISTRY
# ============================================================================

class Tier1Registry:
    """Registry of tier1 agents"""

    _agents = {}

    @classmethod
    def register(cls, agent: EventResponder):
        """Register a tier1 agent"""
        cls._agents[agent.name] = agent

    @classmethod
    def get(cls, name: str) -> Optional[EventResponder]:
        """Get a tier1 agent by name"""
        return cls._agents.get(name)

    @classmethod
    def list(cls) -> Dict[str, EventResponder]:
        """List all registered agents"""
        return cls._agents.copy()

    @classmethod
    def start_all(cls) -> int:
        """Start all registered agents"""
        count = 0
        for agent in cls._agents.values():
            if agent.start():
                count += 1
        return count

    @classmethod
    def stop_all(cls) -> int:
        """Stop all registered agents"""
        count = 0
        for agent in cls._agents.values():
            if agent.stop():
                count += 1
        return count

# ============================================================================
# MAIN (for testing)
# ============================================================================

if __name__ == "__main__":
    logger = setup_agent_logging("tier1-test")
    logger.info("Tier 1 Event Responder - Testing")

    # Create agents
    code_responder = CodeChangeResponder()
    file_responder = FileModificationResponder()
    schedule_responder = ScheduledTaskResponder()

    # Register agents
    Tier1Registry.register(code_responder)
    Tier1Registry.register(file_responder)
    Tier1Registry.register(schedule_responder)

    # Start all agents
    logger.info(f"Starting {len(Tier1Registry.list())} agents...")
    count = Tier1Registry.start_all()
    logger.info(f"Started {count} agents")

    # Run forever
    try:
        import time
        logger.info("Agents running. Press Ctrl+C to stop...")
        while True:
            time.sleep(1)
    except KeyboardInterrupt:
        logger.info("Interrupt received")
    finally:
        logger.info("Stopping all agents...")
        Tier1Registry.stop_all()
        logger.info("Test complete")
