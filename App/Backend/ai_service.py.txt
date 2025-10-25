python
import os
import requests
from typing import Optional
import logging

logger = logging.getLogger(__name__)

class AIService:
    def __init__(self):
        self.grok_api_url = "https://api.x.ai/v1/chat/completions"
        self.openai_api_url = "https://api.openai.com/v1/chat/completions"
    
    async def get_grok_response(self, message: str, api_key: str, conversation_history: list = None) -> str:
        """Get response from Grok (xAI) API"""
        try:
            if not api_key:
                return "⚠️ Grok API key not configured. Please add your xAI API key in settings."
            
            headers = {
                "Authorization": f"Bearer {api_key}",
                "Content-Type": "application/json"
            }
            
            messages = conversation_history or []
            messages.append({
                "role": "user",
                "content": message
            })
            
            payload = {
                "model": "grok-beta",
                "messages": messages,
                "temperature": 0.7,
                "stream": False
            }
            
            response = requests.post(
                self.grok_api_url,
                headers=headers,
                json=payload,
                timeout=60
            )
            
            if response.status_code == 200:
                data = response.json()
                return data['choices'][0]['message']['content']
            elif response.status_code == 401:
                return "❌ Invalid Grok API key. Please check your xAI API key in settings."
            elif response.status_code == 429:
                return "⏸️ Rate limit exceeded. Please try again in a moment."
            else:
                logger.error(f"Grok API error: {response.status_code} - {response.text}")
                return f"❌ Grok API error: {response.status_code}. Please try again."
                
        except requests.exceptions.Timeout:
            return "⏱️ Request timed out. Please try again."
        except Exception as e:
            logger.error(f"Grok API exception: {str(e)}")
            return f"❌ Error communicating with Grok: {str(e)}"
    
    async def get_openai_response(self, message: str, api_key: str, conversation_history: list = None) -> str:
        """Get response from OpenAI API"""
        try:
            if not api_key:
                return "⚠️ OpenAI API key not configured. Please add your OpenAI API key in settings."
            
            headers = {
                "Authorization": f"Bearer {api_key}",
                "Content-Type": "application/json"
            }
            
            messages = conversation_history or []
            messages.append({
                "role": "user",
                "content": message
            })
            
            payload = {
                "model": "gpt-4",
                "messages": messages,
                "temperature": 0.7
            }
            
            response = requests.post(
                self.openai_api_url,
                headers=headers,
                json=payload,
                timeout=60
            )
            
            if response.status_code == 200:
                data = response.json()
                return data['choices'][0]['message']['content']
            elif response.status_code == 401:
                return "❌ Invalid OpenAI API key. Please check your API key in settings."
            elif response.status_code == 429:
                return "⏸️ Rate limit exceeded. Please try again in a moment."
            else:
                logger.error(f"OpenAI API error: {response.status_code} - {response.text}")
                return f"❌ OpenAI API error: {response.status_code}. Please try again."
                
        except requests.exceptions.Timeout:
            return "⏱️ Request timed out. Please try again."
        except Exception as e:
            logger.error(f"OpenAI API exception: {str(e)}")
            return f"❌ Error communicating with OpenAI: {str(e)}"
    
    async def get_ai_response(self, message: str, model: str, grok_key: Optional[str] = None, openai_key: Optional[str] = None, conversation_history: list = None) -> str:
        """Route to appropriate AI service"""
        if model == "grok":
            return await self.get_grok_response(message, grok_key, conversation_history)
        elif model == "chatgpt":
            return await self.get_openai_response(message, openai_key, conversation_history)
        else:
            return "❌ Invalid model specified. Please select Grok or ChatGPT."