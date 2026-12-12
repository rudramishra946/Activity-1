# Activity-1
Back-end devlopment project
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI(title="Quest API")

# Temporary storage
quests = {}

# Request data validation
class Quest(BaseModel):
    title: str
    hearts: int = Field(ge=1, le=3)

# POST API - Create Quest
@app.post("/quests")
def create_quest(quest: Quest):

    quest_id = len(quests) + 1

    new_quest = {
        "quest_id": quest_id,
        "title": quest.title,
        "hearts": quest.hearts
    }

    quests[quest_id] = new_quest

    return {
        "message": "Quest created successfully",
        "data": new_quest
    }


# GET API - Get Quest
@app.get("/quests/{quest_id}")
def get_quest(quest_id: int):

    if quest_id not in quests:
        raise HTTPException(
            status_code=404,
            detail="Quest not found"
        )

    return quests[quest_id]
