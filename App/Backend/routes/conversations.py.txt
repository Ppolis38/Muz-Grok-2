python
from fastapi import APIRouter, HTTPException, Depends
from typing import List
from datetime import datetime
import logging
from motor.motor_asyncio import AsyncIOMotorDatabase

from models import (
    Conversation,
    ConversationCreate,
    ConversationSummary,
    Message,
    MessageCreate
)
from ai_service import AIService
from dependencies import get_database

logger = logging.getLogger(__name__)
router = APIRouter(prefix="/conversations", tags=["conversations"])
ai_service = AIService()

@router.post("", response_model=Conversation)
async def create_conversation(
    conversation: ConversationCreate,
    db: AsyncIOMotorDatabase = Depends(get_database)
):
    """Create a new conversation"""
    conv_dict = Conversation(
        title=conversation.title or "New Conversation",
        messages=[]
    ).dict()
    
    result = await db.conversations.insert_one(conv_dict)
    conv_dict["_id"] = str(result.inserted_id)
    
    return Conversation(**conv_dict)

@router.get("", response_model=List[ConversationSummary])
async def get_conversations(
    db: AsyncIOMotorDatabase = Depends(get_database)
):
    """Get all conversations"""
    conversations = await db.conversations.find().sort("timestamp", -1).to_list(100)
    
    summaries = []
    for conv in conversations:
        summaries.append(
            ConversationSummary(
                id=conv["id"],
                title=conv["title"],
                timestamp=conv["timestamp"],
                message_count=len(conv.get("messages", []))
            )
        )
    
    return summaries

@router.get("/{conversation_id}", response_model=Conversation)
async def get_conversation(
    conversation_id: str,
    db: AsyncIOMotorDatabase = Depends(get_database)
):
    """Get a specific conversation with messages"""
    conversation = await db.conversations.find_one({"id": conversation_id})
    
    if not conversation:
        raise HTTPException(status_code=404, detail="Conversation not found")
    
    return Conversation(**conversation)

@router.delete("/{conversation_id}")
async def delete_conversation(
    conversation_id: str,
    db: AsyncIOMotorDatabase = Depends(get_database)
):
    """Delete a conversation"""
    result = await db.conversations.delete_one({"id": conversation_id})
    
    if result.deleted_count == 0:
        raise HTTPException(status_code=404, detail="Conversation not found")
    
    return {"success": True}

@router.post("/{conversation_id}/messages")
async def send_message(
    conversation_id: str,
    message_data: MessageCreate,
    db: AsyncIOMotorDatabase = Depends(get_database)
):
    """Send a message and get AI response"""
    conversation = await db.conversations.find_one({"id": conversation_id})
    
    if not conversation:
        raise HTTPException(status_code=404, detail="Conversation not found")
    
    # Create user message
    user_message = Message(
        conversation_id=conversation_id,
        role="user",
        content=message_data.content,
        timestamp=datetime.utcnow()
    )
    
    # Build conversation history for context
    conversation_history = []
    for msg in conversation.get("messages", []):
        conversation_history.append({
            "role": msg["role"],
            "content": msg["content"]
        })
    
    # Get AI response
    ai_content = await ai_service.get_ai_response(
        message=message_data.content,
        model=message_data.model,
        grok_key=message_data.grok_key,
        openai_key=message_data.openai_key,
        conversation_history=conversation_history
    )
    
    # Create AI message
    ai_message = Message(
        conversation_id=conversation_id,
        role="assistant",
        content=ai_content,
        timestamp=datetime.utcnow(),
        model=message_data.model
    )
    
    # Update conversation title if it's the first message
    update_data = {
        "$push": {
            "messages": {
                "$each": [user_message.dict(), ai_message.dict()]
            }
        }
    }
    
    if len(conversation.get("messages", [])) == 0:
        # Generate title from first message (first 50 chars)
        title = message_data.content[:50] + ("..." if len(message_data.content) > 50 else "")
        update_data["$set"] = {"title": title}
    
    await db.conversations.update_one(
        {"id": conversation_id},
        update_data
    )
    
    return {
        "user_message": user_message,
        "ai_message": ai_message
    }