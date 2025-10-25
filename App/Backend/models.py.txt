python
from pydantic import BaseModel, Field
from typing import List, Optional
from datetime import datetime
import uuid

class Message(BaseModel):
    id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    conversation_id: str
    role: str  # 'user' or 'assistant'
    content: str
    timestamp: datetime = Field(default_factory=datetime.utcnow)
    model: Optional[str] = None

    class Config:
        json_encoders = {
            datetime: lambda v: v.isoformat()
        }

class MessageCreate(BaseModel):
    content: str
    model: str  # 'grok' or 'chatgpt'
    grok_key: Optional[str] = None
    openai_key: Optional[str] = None

class Conversation(BaseModel):
    id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    title: str = "New Conversation"
    timestamp: datetime = Field(default_factory=datetime.utcnow)
    messages: List[Message] = []

    class Config:
        json_encoders = {
            datetime: lambda v: v.isoformat()
        }

class ConversationCreate(BaseModel):
    title: Optional[str] = "New Conversation"

class ConversationSummary(BaseModel):
    id: str
    title: str
    timestamp: datetime
    message_count: int

    class Config:
        json_encoders = {
            datetime: lambda v: v.isoformat()
        }