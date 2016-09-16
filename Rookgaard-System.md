# Rookgaard System
>for OTHire, it sends players to rook once they reach level 5

Add this to your Configmanager.cpp:

	m_confInteger[LEVEL_TO_ROOK] = getGlobalNumber(L, "LevelToRook", 5);
	m_confInteger[ROOK_TEMPLE_ID] = getGlobalNumber(L, "RookTempleId", 1);[/CODE]

Add this to  your configmanager.h:

	LEVEL_TO_ROOK,
	ROOK_TEMPLE_ID,

Add this to your players.cpp:

	void Player::sendToRook()
	{
	    setVocation(VOCATION_NONE);
	
	    level = 1;
	    healthMax = 150;
	    manaMax = 0;
	    manaSpent = 0;
	    magLevel= 0;
	#ifdef __PROTOCOL_76__
	    soul = 100;
	    soulMax = 100;
	#endif // __PROTOCOL_76__
	    capacity = 400;
	    experience = 0;
	
	    for (int32_t i = SKILL_FIRST; i <= SKILL_LAST; ++i) {
	        skills[i][SKILL_LEVEL]= 10;
	        skills[i][SKILL_TRIES]= 0;
	    }
	
	    for (int32_t i = SLOT_FIRST; i < SLOT_LAST; ++i) {
	        if (inventory[i]) {
	            g_game.internalRemoveItem(inventory[i]);
	        }
	    }
	
	    __internalAddThing(SLOT_BACKPACK, Item::CreateItem(1987));
	    __internalAddThing(SLOT_RIGHT, Item::CreateItem(2382));
	    if (getSex() == PLAYERSEX_MALE)
	        __internalAddThing(SLOT_ARMOR, Item::CreateItem(2650));
	    else
	        __internalAddThing(SLOT_ARMOR, Item::CreateItem(2651));
	
	    Town* town = Towns::getInstance().getTown(g_config.getNumber(ConfigManager::ROOK_TEMPLE_ID));
	    if (town) {
	        setTown(town->getTownID());
	        loginPosition = town->getTemplePosition();
	    }
	}

Now compare this Function with your Die Function and add what needs to be added.

	void Player::die()
	{
	    ConditionEnd_t conditionEndReason = CONDITIONEND_DIE;
	    if(getZone() == ZONE_PVP){
	        conditionEndReason = CONDITIONEND_ABORT;
	    }
	
	    for(ConditionList::iterator it = conditions.begin(); it != conditions.end();){
	        if((*it)->isPersistent()){
	            Condition* condition = *it;
	            it = conditions.erase(it);
	
	            condition->endCondition(this, conditionEndReason);
	
	            bool lastCondition = !hasCondition(condition->getType(), false);
	            onEndCondition(condition->getType(), lastCondition);
	            delete condition;
	        }
	        else{
	            ++it;
	        }
	    }
	
	    if(getZone() != ZONE_PVP){
	        loginPosition = masterPos;
	
	        if(skillLoss){
	            uint64_t expLost = getLostExperience();
	
	            //Level loss
	            removeExperience(expLost, false);
	            double lostPercent = 1. - (double(experience - expLost) / double(experience)); // 0.1 if 10% was lost
	
	            //Magic level loss
	            uint64_t sumMana = 0;
	            uint64_t lostMana = 0;
	
	            for(uint32_t i = 1; i <= magLevel; ++i){
	                sumMana += vocation->getReqMana(i);
	            }
	
	            sumMana += manaSpent;
	
	            double lostPercentMana = lostPercent * lossPercent[LOSS_MANASPENT] / 100;
	            lostMana = (uint64_t)std::ceil(sumMana * lostPercentMana);
	
	            while((uint64_t)lostMana > manaSpent && magLevel > 0){
	                lostMana -= manaSpent;
	                manaSpent = vocation->getReqMana(magLevel);
	                magLevel--;
	            }
	
	            manaSpent = std::max((uint64_t)0, (uint64_t)manaSpent - lostMana);
	            magLevelPercent = Player::getPercentLevel(manaSpent, vocation->getReqMana(magLevel + 1));
	
	            //Skill loss
	            uint32_t lostSkillTries;
	            uint32_t sumSkillTries;
	            for(uint32_t i = 0; i <= 6; ++i){
	                lostSkillTries = 0;
	                sumSkillTries = 0;
	
	                for(uint32_t c = 11; c <= skills[i][SKILL_LEVEL]; ++c) {
	                    sumSkillTries += vocation->getReqSkillTries(i, c);
	                }
	
	                sumSkillTries += skills[i][SKILL_TRIES];
	                double lossPercentSkill = lostPercent * lossPercent[LOSS_SKILLTRIES] / 100;
	                lostSkillTries = (uint32_t)std::ceil(sumSkillTries * lossPercentSkill);
	
	                while(lostSkillTries > skills[i][SKILL_TRIES]){
	                    lostSkillTries -= skills[i][SKILL_TRIES];
	                    skills[i][SKILL_TRIES] = vocation->getReqSkillTries(i, skills[i][SKILL_LEVEL]);
	                    if(skills[i][SKILL_LEVEL] > 10){
	                        skills[i][SKILL_LEVEL]--;
	                    }
	                    else{
	                        skills[i][SKILL_LEVEL] = 10;
	                        skills[i][SKILL_TRIES] = 0;
	                        lostSkillTries = 0;
	                        break;
	                    }
	                }
	
	                skills[i][SKILL_TRIES] = std::max((int32_t)0, (int32_t)(skills[i][SKILL_TRIES] - lostSkillTries));
	            }
	           
	            //Level loss
	            uint32_t newLevel = level;
	            uint32_t oldLevel = level;
	            while((uint64_t)(experience - getLostExperience()) < Player::getExpForLevel(newLevel)){
	                if(newLevel > 1)
	                    newLevel--;
	                else
	                    break;
	            }
	
	            if(newLevel != level){
	
	                uint32_t levelToRook = g_config.getNumber(ConfigManager::LEVEL_TO_ROOK);
	                bool rooked = false;
	                if((newLevel <= levelToRook) && getVocationId() != 0) {
	                    sendToRook();
	                    rooked = true;
	                }
	
	                if (rooked) {
	                    newLevel = 1;
	                }
	
	                std::stringstream lvMsg;
	                lvMsg << "You were downgraded from level " << oldLevel << " to level " << newLevel << ".";
	                sendTextMessage(MSG_EVENT_ADVANCE, lvMsg.str());
	            }
	        }
	
	        Creature::die();
	        std::string death_msg = g_config.getString(ConfigManager::DEATH_MSG);
	        if(death_msg.length() > 0)
	            sendTextMessage(MSG_EVENT_DEFAULT, death_msg);
	    }
	    else{
	        preSave();
	        setDropLoot(true);
	        setLossSkill(true);
	        sendStats();
	        g_game.internalTeleport(this, getTemplePosition());
	        g_game.addCreatureHealth(this);
	        onThink(EVENT_CREATURE_THINK_INTERVAL);
	    }
	}

Now in your player.h add this line:

	void sendToRook();

Just before these lines:

	void onDie();
	void die();

To remove the house, adds this to login.lua

	-- remove house if player was sent to rook
	if getPlayerVocation(cid) <= 0 then
		local house = House.getHouseByOwner(cid)
		house:setOwner(0) --Remove the house from the player, the server takes care of the rest
	end