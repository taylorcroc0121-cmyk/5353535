local ReplicatedStorage = game:GetService("ReplicatedStorage");
local BrainLogic = require(script.Parent.BrainLogic);
local WalkLogic = require(script.Parent.WalkLogic);
local LineFit = require(script.Parent.LineFit);
local LifeSpots = require(script.Parent.LifeSpots);
local LifeLogic = require(script.Parent.LifeLogic);
local Arsenal = require(script.Parent.Arsenal);
local u1 = {
    AnimRow = require(script.Parent.Parent.AnimRow),
    GestureRoom = require(script.Parent.GestureRoom),
    WarnOnce = require(script.Parent.Parent.WarnOnce),
    BondSync = require(script.Parent.BondSync),
    Soft = require(script.Parent.Parent.World.Soft)
};
local FirstAidMath = require(script.Parent.FirstAidMath);
local Seen = require(script.Parent.Seen);
local Memory = require(script.Parent.Memory);
local Traits = require(script.Parent.Traits);
local Fear = require(script.Parent.Fear);
local Chains = require(script.Parent.Chains);
local HelperFlee = require(script.Parent.HelperFlee);
local MedicSeek = require(script.Parent.MedicSeek);
local SizeFight = require(script.Parent.SizeFight);
local DummyLines = require(ReplicatedStorage.Shared.Config.DummyLines);
local Tools = require(ReplicatedStorage.Shared.Config.Tools);
local Who = require(script.Parent.Parent.MP.Who);
local Treat = require(ReplicatedStorage.Shared.Body.Treat);
local u2 = {
    Tune = require(script.Parent.CrowdTune)
};
local Tune = u2.Tune;
local Tune2 = BrainLogic.Tune;
local u3 = {
    Names = require(script.Parent.Names),
    Wounds = require(ReplicatedStorage.Shared.Body.Wounds),
    Vitals = require(ReplicatedStorage.Shared.Body.Vitals),
    FALLS = DummyLines.KindTopics.Falls,
    EYES = Vector3.new(0, 1.5, 0)
};
u2.NoMines = table.freeze({});
u2.hooks = {
    grave = function(p4: string, p5: any, p6: boolean?, p7: any) -- Line: 53, Name: grave
    end,

    graveSpot = function(p8) -- Line: 54, Name: graveSpot
        return nil;
    end,

    removeCorpse = function(p9) -- Line: 55, Name: removeCorpse
    end,

    brawlHint = function() -- Line: 56, Name: brawlHint
    end,

    punchPlayer = function(p10: any, p11: string, p12: string?, p13: any) -- Line: 57, Name: punchPlayer
    end,

    sizeMove = function(p14: any, p15: any, p16: boolean, p17: boolean?, p18: any) -- Line: 59, Name: sizeMove
    end,

    sizeThink = function(p19) -- Line: 60, Name: sizeThink
    end,

    atHit = function(p20: any, p21: string?, p22: function) -- Line: 62, Name: atHit
        p22();
    end,

    contact = function(p23: any, p24: string, p25: any, p26: vector) -- Line: 64, Name: contact
        p25.part = p24;
        p25.localPos = {
            X = 0,
            Y = 0,
            Z = -0.4
        };
        p25.dir = {
            X = 0,
            Y = 0,
            Z = 1
        };

        return p23:applyHit(p25, p23.pos, false, false);
    end,

    spotClear = function(p27) -- Line: 68, Name: spotClear
        return true;
    end,

    deckSpots = function() -- Line: 69, Name: deckSpots
        return {};
    end,

    floorAt = function(p28) -- Line: 70, Name: floorAt
        return nil;
    end,

    flags = function(p29, p30) -- Line: 73, Name: flags
    end,

    lookAway = function(p31: any, p32: number) -- Line: 74, Name: lookAway
        return nil;
    end,

    canSee = function(p33, p34) -- Line: 76, Name: canSee
        return true;
    end,

    seatAlive = function(p35) -- Line: 79, Name: seatAlive
        return p35.Parent ~= nil;
    end,

    talk = function(p36, p37) -- Line: 81, Name: talk
    end,

    revived = function(p38, p39) -- Line: 83, Name: revived
    end,

    firstAider = function(p40) -- Line: 86, Name: firstAider
    end,

    treat = function(p41: any, p42: string, p43: string?, p44: any) -- Line: 87, Name: treat
        -- upvalues: Treat (copy)
        local v45 = Treat.pick(p41.body, p42, p43 or "UpperTorso");

        if v45 then
            return p41.body:treat(p42, v45);
        end;

        return nil;
    end,

    sewNext = function(p46) -- Line: 91, Name: sewNext
        return nil, nil;
    end,

    charge = function(p47) -- Line: 92, Name: charge
    end,

    care = function(p48: any, p49: string, p50: any) -- Line: 94, Name: care
        if p49 == "CprTick" then
            return p48.body:cprTick(p50 and p50.gap or 0);
        end;

        if p49 == "CprRevive" then
            return p48.body:cprRevive();
        end;

        if p49 == "Defib" then
            return p48.body:defib();
        end;

        return nil;
    end,

    jolt = function(p51, p52) -- Line: 100, Name: jolt
    end,

    mines = function() -- Line: 102, Name: mines
        -- upvalues: u2 (copy)
        return u2.NoMines;
    end,

    woke = function(p53) -- Line: 104, Name: woke
    end,

    asleep = function(p54) -- Line: 107, Name: asleep
        return false;
    end,

    holding = function() -- Line: 109, Name: holding
        return nil;
    end,

    bodies = function() -- Line: 111, Name: bodies
        -- upvalues: u2 (copy)
        return u2.NoMines;
    end,

    refereeOf = function(p55) -- Line: 113, Name: refereeOf
        return nil;
    end,

    idOf = function(p56) -- Line: 115, Name: idOf
        return nil;
    end,

    stepClear = function(p57, p58, p59) -- Line: 117, Name: stepClear
        return true;
    end,

    onHim = function(p60) -- Line: 119, Name: onHim
    end
};
u3.URGENT = {
    Pain = true,
    Panic = true,
    Fire = true,
    Beg = true,
    Bees = true,
    Drown = true,
    Held = true,
    Balloon = true,
    Shock = true,
    Scared = true,
    CallHelp = true,
    Curious = true
};
u3.GRIEF_HUSH = {
    Calm = true,
    Greet = true,
    Cheer = true,
    Dance = true,
    Pet = true
};
u3.TURNS_AT_DEATH = {
    Help = true,
    HandUp = true,
    PairHelp = true
};
u3.HELP_STATES = {
    Crawl = true,
    CrawlRest = true,
    Writhe = true,
    Down = true,
    OutCold = true,
    Worm = true,
    SpineLimp = true,
    Hurt = true,
    Woozy = true
};
u3.BRAWL_BITE_PARTS = { "UpperTorso", "LeftUpperArm", "RightUpperArm", "LowerTorso", "Head", "LeftUpperLeg", "RightUpperLeg" };
local u61 = {};
local u62 = {};
local u63 = {};
local u64 = {};
local u65 = {};
local u66 = 0;
local u67 = 0;
local u68 = 0;
local u69 = 0;
local u70 = 0;
local u71 = 0;
local u72 = {
    pos = nil,
    dir = nil,
    eye = nil,
    tool = nil,
    down = false,
    untouchable = false,
    sky = nil,
    time = nil
};
local u73 = u72;
local u74 = false;
local u75 = false;
local u76 = false;
local u77 = false;
u1.fightBack = {
    on = false,
    dice = Random.new()
};
local u78 = true;
local u79 = true;
local u80 = {};
local u81 = {};
local u82 = {};
local u83 = nil;
local u84 = {};
u1.ringIn = 0;
local u85 = nil;
local u86 = {};
local u87 = 0;
local u88 = nil;
local u89 = nil;
local u90 = 0;
local u91 = 1;
local u92 = false;
local u93 = {};
local u94 = {};
local u95 = {};
local u96 = 0;
local u97 = false;
local u98 = {
    nearSet = {}
};
local v99 = {
    nearSet = {}
};
local u100 = {};
local CrowdThings = require(script.Parent.CrowdThings);
u1.FoeView = require(script.Parent.FoeView);
u1.FairFight = require(ReplicatedStorage.Shared.Rules.FairFight);
CrowdThings.Settle = require(script.Parent.Settle);
local u101 = Random.new():NextInteger(1, 2147483646);

local function dice() -- Line: 196
    -- upvalues: u101 (ref)
    u101 = u101 * 16807 % 2147483647;

    return (u101 - 1) / 2147483646;
end;

local function keyOf(p102: number, p103: number, p104: number) -- Line: 201
    local v105 = math.floor(p102 / p104) * 100003 + math.floor(p103 / p104);

    return v105 - v105 ~= 0 and 0 or v105;
end;

local function nearest(p106: any, p107: number, p108: function) -- Line: 228
    -- upvalues: Tune (copy), u63 (copy)
    local pos = p106.pos;
    local CellSize = Tune.CellSize;
    local math_ceil_ret = math.ceil(p107 / CellSize);
    local math_floor_ret = math.floor(pos.X / CellSize);
    local math_floor_ret2 = math.floor(pos.Z / CellSize);

    if math.abs(math_floor_ret) + math.abs(math_floor_ret2) >= 1000000000000000 then
        return nil;
    end;

    local v109 = p107 * p107;
    local v110 = nil;

    for i = math_floor_ret - math_ceil_ret, math_floor_ret + math_ceil_ret do
        local v111 = i;

        for i2 = math_floor_ret2 - math_ceil_ret, math_floor_ret2 + math_ceil_ret do
            local v112 = u63[v111 * 100003 + i2];
            local v113;

            if v112 then
                v113 = i2;

                for _, v in v112 do
                    if v ~= p106 then
                        local v114 = v.pos.X - pos.X;
                        local v115 = v.pos.Z - pos.Z;
                        local v116 = v114 * v114 + v115 * v115;

                        if v116 <= v109 and p108(v, p106) then
                            v110 = v;
                            v109 = v116;
                        end;
                    end;
                end;
            else
                v113 = i2;
            end;
        end;
    end;

    return v110;
end;

u2.nearest = nearest;

local function wake(p117: any, p118: number) -- Line: 264
    -- upvalues: u67 (ref), Tune (copy), u2 (copy), u62 (copy)
    if p117.removed or not p117.lastThink then
        return;
    end;

    local math_max_ret = math.max(u67 + p118, p117.lastThink + Tune.WakeMinGap);
    p117.alertUntil = math.max(p117.alertUntil or 0, math_max_ret + Tune.AlertSeconds);
    u2.hooks.woke(p117);

    if math_max_ret < p117.nextThink or p117.nextThink <= u67 then
        p117.nextThink = math.min(p117.nextThink, math_max_ret);

        if not p117.woken then
            p117.woken = true;
            table.insert(u62, p117);
        end;
    end;
end;

local function threat(p119: any, p120: boolean, p121: string, p122: string, p123: boolean?) -- Line: 286
    -- upvalues: u72 (ref), u1 (copy), u67 (ref), Tune (copy), wake (copy)
    local v124 = p119[p122];

    if p120 then
        p120 = p119.threatBy == u72 and true or not u1.hitHolds(p119, p119.threatBy);
    end;

    if p120 then
        if not v124 or u67 - v124 > Tune.ThreatMemory then
            p119[p121] = u67;
        end;

        v124 = u67;
        p119[p122] = u67;

        if not (p123 or p119.threatBy ~= u72 and u67 - (p119.threatAt or (-1 / 0)) <= Tune.ThreatMemory) then
            local who = u72.who;
            p119.threatBy = u72;
            p119.threatWho = who;
            p119.threatAt = u67;
        end;
    end;

    if not v124 or u67 - v124 > Tune.ThreatMemory then
        return false;
    end;

    local v125 = p119[p121] + (Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (p119.id * 0.6180339887 % 1));

    if u67 >= v125 then
        return true;
    end;

    wake(p119, v125 - u67);

    return false;
end;

local function inMind(p126: any, p127: string) -- Line: 310
    -- upvalues: u67 (ref), Tune (copy)
    return u67 - (p126[p127] or -1000000000) <= Tune.ThreatMemory;
end;

local function gunOn(p128: any, p129: vector, p130: number) -- Line: 323
    -- upvalues: u72 (ref), Tune2 (copy), Seen (copy)
    local dir = u72.dir;

    if dir == nil or (p130 <= 0.01 or Tune2.AimRadius < p130) then
        return false;
    end;

    return p129.Unit:Dot(dir) >= Tune2.AimConeDot and true or Seen.barrelOn(u72.eye or u72.pos, dir, p128.pos, p128.rig and p128.rig.size or 1, Tune2.AimConeDot);
end;

local function sees(p131: any, p132: boolean, p133: number, p134: string, p135: string, p136: string) -- Line: 336
    -- upvalues: u72 (ref), Tune2 (copy), u67 (ref), Tune (copy), BrainLogic (copy), u2 (copy), u3 (copy)
    local pos = u72.pos;

    if not (p132 and pos) then
        return false;
    end;

    local v137 = p131[p134];

    if not (v137 and u67 - v137 <= Tune.ThreatMemory or BrainLogic.inView(p131.pos, p131.facing, p131.mind.glanceLeft > 0 and true or (pos - p131.pos).Magnitude <= Tune2.GlanceRange, pos, p133)) then
        return false;
    end;

    local v138 = p131[p135];

    if not (v138 and (u67 - v138 < Tune.SightEvery and u67 >= v138)) then
        local v139 = u2.hooks.canSee(p131.pos + u3.EYES, pos);
        p131[p135] = u67;
        p131[p136] = v139;
    end;

    return p131[p136] == true;
end;

function u2.seesPlayer(p140) -- Line: 355
    -- upvalues: u72 (ref), BrainLogic (copy), Tune2 (copy), u2 (copy), u3 (copy)
    local pos = u72.pos;
    local v141;

    if pos == nil then
        v141 = false;
    else
        v141 = BrainLogic.inView(p140.pos, p140.facing, p140.mind.glanceLeft > 0 and true or (pos - p140.pos).Magnitude <= Tune2.GlanceRange, pos, Tune2.AimRadius) and u2.hooks.canSee(p140.pos + u3.EYES, pos);
    end;

    return v141;
end;

function u1.raiseOf(p142) -- Line: 369
    if p142.use == "Medic" then
        return nil;
    end;

    local use = p142.use;
    local v143;

    if use == "Hitscan" or (use == "Power" or use == "Projectile") then
        v143 = true;
    elseif use == "Special" then
        v143 = p142.kind ~= nil;
    else
        v143 = false;
    end;

    return v143 and "HandsUp" or ((p142.use == "Melee" or (p142.use == "Throw" or p142.use == "Special" and not (p142.spring or p142.liftPerBalloon))) and "BackOff" or "Glance");
end;

u2.raiseOf = u1.raiseOf;

local function threatsOn(p144: any, p145: vector, p146: number) -- Line: 382
    -- upvalues: u72 (ref), u73 (ref), u1 (copy), sees (copy), gunOn (copy), Tune2 (copy), Memory (copy), u79 (ref), u67 (ref), Tune (copy), CrowdThings (copy), u101 (ref), threat (copy)
    if u72.down then
        return false, false;
    end;

    local v147;

    if p144.mind.buddy and u72 == u73 then
        v147 = nil;
    else
        v147 = u72.row;
    end;

    if v147 then
        v147 = u1.raiseOf(v147);
    end;

    local v148;

    if v147 == "HandsUp" then
        v148 = gunOn(p144, p145, p146);
    else
        v148 = false;
    end;

    local v149 = sees(p144, v148, Tune2.AimRadius, "aimSeen", "aimRayAt", "aimRayOk");
    local v150 = Tune2.MeleeRadius + Memory.get(Memory.attitude(p144.mind, u79, u72.who and u72.who.userId), "blade", 0);
    local v151;

    if v147 == "BackOff" then
        v151 = p146 <= v150;
    else
        v151 = false;
    end;

    local v152 = sees(p144, v151, v150, "meleeSeen", "meleeRayAt", "meleeRayOk");
    local v153;

    if v147 == "Glance" or v147 == "BackOff" and v150 < p146 then
        v153 = gunOn(p144, p145, p146);
    else
        v153 = false;
    end;

    local v154 = sees(p144, v153, Tune2.AimRadius, "noteSeen", "noteRayAt", "noteRayOk");

    if v154 and (u67 - (p144.noteSeen or -1000000000) > Tune.ThreatMemory and not p144.wasDead) then
        u101 = u101 * 16807 % 2147483647;
        local v155;

        if (u101 - 1) / 2147483646 < Tune.NoteSay then
            v155 = u72.topic;
        else
            v155 = nil;
        end;

        CrowdThings.see(p144, u72.pos, Tune.NoteSeconds, v155, false);
    end;

    threat(p144, v154, "noteFrom", "noteSeen", true);

    return threat(p144, v149, "aimFrom", "aimSeen"), threat(p144, v152, "meleeFrom", "meleeSeen");
end;

local function rushOn(p156: any, p157: vector, p158: number) -- Line: 408
    -- upvalues: u72 (ref), Tune (copy), BrainLogic (copy)
    local vel = u72.vel;

    if not (vel and (Tune.RushRadius >= p158 and not (p156.seated or (p156.mind.grounded or not BrainLogic.CalmStates[p156.mind.state])))) then
        return false;
    end;

    local Vector3_new_ret = Vector3.new(vel.X, 0, vel.Z);
    local Magnitude = Vector3_new_ret.Magnitude;

    if Magnitude < Tune.RushSpeed then
        return false;
    end;

    local Vector3_new_ret2 = Vector3.new(p157.X, 0, p157.Z);
    local v159 = Vector3_new_ret2:Dot(Vector3_new_ret) / Magnitude;
    local v160;

    if v159 > 0 then
        v160 = Vector3_new_ret2:Dot(Vector3_new_ret2) - v159 * v159 <= Tune.RushLateral * Tune.RushLateral;
    else
        v160 = false;
    end;

    return v160;
end;

function u1.freeOf(p161: any, p162: boolean, p163: boolean?) -- Line: 441
    -- upvalues: BrainLogic (copy), u67 (ref), Tune (copy)
    if p161.task or p161.chat and not p162 or (p161.ringFight or (p161.ringLeave or (BrainLogic.kindOf(p161.mind, p161.body) ~= "Calm" or (p161.pullSelf or p161.pullNeed)))) then
        return false;
    end;

    if p161.rig and (p161.rig.frozen or p161.rig.asleep) then
        return false;
    end;

    local mind = p161.mind;

    if mind.grounded or (mind.panicLeft > 0 or (mind.lookLeft > 0 or p161.restFrom and u67 < p161.restFrom + Tune.HandUpUpMax)) or p161.restUntil and u67 < p161.restUntil then
        return false;
    end;

    local v164;

    if BrainLogic.CalmStates[mind.state] == true or mind.state == "Investigate" then
        v164 = true;
    elseif p163 == true then
        v164 = mind.state == "Errand";
    else
        v164 = false;
    end;

    return v164;
end;

local function standsStill(p165) -- Line: 462
    -- upvalues: BrainLogic (copy)
    local mind = p165.mind;
    local v166 = not mind.grounded;

    if v166 then
        if mind.state == "Wander" then
            v166 = false;
        else
            v166 = BrainLogic.CalmStates[mind.state] == true;
        end;
    end;

    return v166;
end;

u3.STEPS_ASIDE = {
    Idle = true,
    Life = true,
    Chat = true
};
u3.STEP_TURNS = { 0, 0.7853981633974483, -0.7853981633974483, 1.5707963267948966, -1.5707963267948966 };

local function atOwnSpot(p167) -- Line: 470
    local life = p167.life;
    local v168;

    if life == nil or p167.mind.state ~= "Life" then
        v168 = false;
    else
        v168 = (p167.pos.X - life.pos.X) ^ 2 + (p167.pos.Z - life.pos.Z) ^ 2 <= 6.25;
    end;

    return v168;
end;

local function givesWay(p169, p170) -- Line: 484
    -- upvalues: u3 (copy)
    if not u3.STEPS_ASIDE[p170.mind.state] then
        return true;
    end;

    local life = p169.life;
    local v171;

    if life == nil or p169.mind.state ~= "Life" then
        v171 = false;
    else
        v171 = (p169.pos.X - life.pos.X) ^ 2 + (p169.pos.Z - life.pos.Z) ^ 2 <= 6.25;
    end;

    local life2 = p170.life;
    local v172;

    if life2 == nil or p170.mind.state ~= "Life" then
        v172 = false;
    else
        v172 = (p170.pos.X - life2.pos.X) ^ 2 + (p170.pos.Z - life2.pos.Z) ^ 2 <= 6.25;
    end;

    if v171 == v172 then
        return p170.id < p169.id;
    end;

    return v172;
end;

local function bodyNear(p173: vector, p174: any, p175: any) -- Line: 499
    -- upvalues: WalkLogic (copy), u2 (copy), u1 (copy), u73 (ref)
    local v176 = WalkLogic.Tune.BodyTouch ^ 2;
    local v177 = p174 and (p174.rig and p174.rig.parts) and p174.rig.parts.HumanoidRootPart;

    if v177 then
        v177 = v177.CFrame - v177.Position + p173;
    end;

    local v178 = p174 and p174.rig and (p174.rig.size or 1) or 1;

    for _, v in u2.hooks.bodies() do
        local v179;

        if v == p174 or v == p175 then
            v179 = false;
        else
            v179 = v.rig and v.rig.parts and v.rig.parts.HumanoidRootPart;
        end;

        local v180;

        if v179 then
            v180 = (v179.Position.X - p173.X) ^ 2 + (v179.Position.Z - p173.Z) ^ 2;
        else
            v180 = v179;
        end;

        if v180 and (v180 < v176 or v177 and (v180 < (u1.GestureRoom.Far * math.max(v178, v.rig.size or 1)) ^ 2 and (v179.CFrame.UpVector.Y > 0.7 and v180 < u1.GestureRoom.need(u1.GestureRoom.Reach.Rest, v177, p174.rig.size or 1, v179.CFrame, v.rig.size or 1) ^ 2))) then
            return true;
        end;
    end;

    local pos = u73.pos;

    if pos and (pos.X - p173.X) ^ 2 + (pos.Z - p173.Z) ^ 2 < v176 then
        return true;
    end;

    for _, v in u1.rowOf do
        if v.pos and (v.pos.X - p173.X) ^ 2 + (v.pos.Z - p173.Z) ^ 2 < v176 then
            return true;
        end;
    end;

    return false;
end;

function u2.spotFree(p181: vector, p182: any) -- Line: 526
    -- upvalues: u85 (ref), bodyNear (copy)
    local v183 = u85 and u85(p181);
    local v184 = not v183 and not bodyNear(p181, p182, nil);

    return v184;
end;

local function roomStep(p185: vector, p186: vector, p187: number, p188: number, p189: any, p190: any, p191: any) -- Line: 530
    -- upvalues: u3 (copy), u85 (ref), bodyNear (copy), u2 (copy)
    local Vector3_new_ret = Vector3.new(p185.X - p186.X, 0, p185.Z - p186.Z);
    local v192;

    if Vector3_new_ret.Magnitude > 0.05 then
        v192 = Vector3_new_ret.Unit;
    else
        local math_cos_ret = math.cos(p187);
        local math_sin_ret = math.sin(p187);
        v192 = Vector3.new(math_cos_ret, 0, math_sin_ret);
    end;

    for _, v in u3.STEP_TURNS do
        local math_cos_ret = math.cos(v);
        local math_sin_ret = math.sin(v);
        local v193 = p185 + Vector3.new(v192.X * math_cos_ret - v192.Z * math_sin_ret, 0, v192.X * math_sin_ret + v192.Z * math_cos_ret) * p188;

        if not (u85 and u85(v193) or (bodyNear(v193, p190, p191) or not u2.hooks.stepClear(p189, p185, v193))) then
            return v193;
        end;
    end;

    return nil;
end;

local function faceToFace(p194, p195) -- Line: 543
    -- upvalues: Tune (copy)
    local v196 = (p195.Position - p194.Position) * Vector3.new(1, 0, 1);
    local v197;

    if v196.Magnitude > 0.05 and p194.CFrame.LookVector:Dot(v196.Unit) >= Tune.TalkFacing then
        v197 = p195.CFrame.LookVector:Dot(-v196.Unit) >= Tune.TalkFacing;
    else
        v197 = false;
    end;

    return v197;
end;

local function armsOf(p198) -- Line: 550
    -- upvalues: u1 (copy)
    local GestureRoom = u1.GestureRoom;
    local talkGesture = p198.talkGesture;

    return talkGesture and talkGesture == p198.talkOrdered and GestureRoom.Reach[talkGesture] or p198.puppet and GestureRoom.playing(p198.rig) or (p198.mind and p198.mind.state == "Chat" and GestureRoom.Reach["ChatGesture" .. 1 + (p198.seed or 0) % 3] or GestureRoom.Reach.Rest);
end;

u3.ON_SPOT = {
    Errand = true,
    TalkPose = true
};

local function onSpot(p199) -- Line: 558
    -- upvalues: u3 (copy)
    local mind = p199.mind;
    local errand = p199.errand;
    local v200 = not mind.grounded;

    if v200 then
        if u3.ON_SPOT[mind.state] == true then
            v200 = errand == nil and true or (p199.pos.X - errand.pos.X) ^ 2 + (p199.pos.Z - errand.pos.Z) ^ 2 <= 1.44;
        else
            v200 = false;
        end;
    end;

    return v200;
end;

local function armsNeed(p201, p202, p203, p204) -- Line: 562
    -- upvalues: u1 (copy), armsOf (copy)
    local v205 = p201.rig and (p201.rig.size or 1) or 1;
    local v206 = p203.rig and (p203.rig.size or 1) or 1;
    local GestureRoom = u1.GestureRoom;
    local v207 = GestureRoom.need(armsOf(p201), p202.CFrame, v205, p204.CFrame, v206);
    local need = GestureRoom.need;
    local v208 = armsOf(p203);

    return math.max(v207, need(v208, p204.CFrame, v206, p202.CFrame, v205));
end;

local function rootOf(p209) -- Line: 566
    return p209.rig and p209.rig.parts and p209.rig.parts.HumanoidRootPart;
end;

local function armsMeet(p210, p211) -- Line: 570
    -- upvalues: BrainLogic (copy), u3 (copy), armsNeed (copy)
    local v212 = p211.rig and p211.rig.parts and p211.rig.parts.HumanoidRootPart;
    local v213 = p210.rig and p210.rig.parts and p210.rig.parts.HumanoidRootPart;
    local mind = p210.mind;
    local v214 = not mind.grounded;

    if v214 then
        if mind.state == "Wander" then
            v214 = false;
        else
            v214 = BrainLogic.CalmStates[mind.state] == true;
        end;
    end;

    local v215;

    if v214 then
        if v212 == nil or v213 == nil then
            v215 = false;
        else
            v215 = ((v213.Position - v212.Position) * Vector3.new(1, 0, 1)).Magnitude < armsNeed(p211, v212, p210, v213);
        end;
    else
        local mind2 = p210.mind;
        local errand = p210.errand;
        v215 = not mind2.grounded;

        if v215 then
            if u3.ON_SPOT[mind2.state] == true then
                v215 = errand == nil and true or (p210.pos.X - errand.pos.X) ^ 2 + (p210.pos.Z - errand.pos.Z) ^ 2 <= 1.44;
            else
                v215 = false;
            end;
        end;

        if v215 then
            if v212 == nil or v213 == nil then
                v215 = false;
            else
                v215 = ((v213.Position - v212.Position) * Vector3.new(1, 0, 1)).Magnitude < armsNeed(p211, v212, p210, v213);
            end;
        end;
    end;

    return v215;
end;

local function roomFor(p216: number, p217: number) -- Line: 575
    -- upvalues: Tune (copy)
    return math.clamp(p216 - p217 + Tune.RoomPast, Tune.HeadStep, Tune.RoomStepMax);
end;

local function puppetPartner(p218, p219) -- Line: 580
    -- upvalues: u1 (copy), u2 (copy), armsNeed (copy), Tune (copy), u67 (ref)
    local v220 = (u1.GestureRoom.Far * (p218.rig and (p218.rig.size or 1) or 1)) ^ 2;
    local v221 = nil;
    local v222 = 0;

    for _, v in u2.hooks.bodies() do
        local v223 = v.puppet and not v.mpMind and not (v.onPlayer or v.onToy) and (not v.eaten and v.rig and (not v.rig.held and v.rig.parts)) and v.rig.parts.HumanoidRootPart;

        if v223 then
            local v224 = (v223.Position.X - p219.Position.X) ^ 2 + (v223.Position.Z - p219.Position.Z) ^ 2;

            if v224 < v220 and v223.CFrame.UpVector.Y > 0.7 then
                local v225 = armsNeed(p218, p219, v, v223);
                local v226;

                if v224 < Tune.TalkRoom ^ 2 then
                    local v227 = (v223.Position - p219.Position) * Vector3.new(1, 0, 1);
                    local v228;

                    if v227.Magnitude > 0.05 and p219.CFrame.LookVector:Dot(v227.Unit) >= Tune.TalkFacing then
                        v228 = v223.CFrame.LookVector:Dot(-v227.Unit) >= Tune.TalkFacing;
                    else
                        v228 = false;
                    end;

                    v226 = not v228 and 0 or Tune.TalkRoom;
                else
                    v226 = 0;
                end;

                local math_max_ret = math.max(v225, v226);
                local v229;

                if v224 < Tune.ElbowRoom ^ 2 then
                    v229 = Tune.StepAside;
                elseif v224 < math_max_ret ^ 2 then
                    local v230 = math_max_ret - math.sqrt(v224) + Tune.RoomPast;
                    v229 = math.clamp(v230, Tune.HeadStep, Tune.RoomStepMax);
                else
                    v229 = nil;
                end;

                if v229 then
                    v222 = v229;
                    v221 = v;
                    v220 = v224;
                end;
            end;
        end;
    end;

    local v231;

    if v221 then
        v231 = v221.rig.parts.HumanoidRootPart.Position;
    else
        v231 = v221;
    end;

    local v232;

    if v221 == nil then
        v232 = false;
    else
        v232 = p218.roomPeer == v221;
    end;

    local roomPeerAt = p218.roomPeerAt;
    local roomPeerT = p218.roomPeerT;
    p218.roomPeer = v221;
    p218.roomPeerAt = v231;
    p218.roomPeerT = u67;
    local v233;

    if v232 then
        v233 = p218.roomPeerSince or u67;
    else
        v233 = u67;
    end;

    p218.roomPeerSince = v233;

    if v232 and (v231 and (roomPeerT < u67 and Vector3.new(v231.X - roomPeerAt.X, 0, v231.Z - roomPeerAt.Z).Magnitude <= Tune.PuppetStill * (u67 - roomPeerT))) then
        return v221, v222;
    end;

    return nil, 0;
end;

function u1.makeRoom(p234) -- Line: 608
    -- upvalues: u67 (ref), nearest (copy), Tune (copy), standsStill (copy), u1 (copy), armsMeet (copy), armsNeed (copy), armsOf (copy), roomStep (copy), u3 (copy), Who (copy), puppetPartner (copy), u2 (copy)
    if p234.roomNone and u67 < p234.roomNone then
        return nil;
    end;

    p234.roomLooks = (p234.roomLooks or 0) + 1;
    local v235 = p234.rig and p234.rig.parts and p234.rig.parts.HumanoidRootPart;
    local v236 = nearest(p234, Tune.ElbowRoom, standsStill);
    local StepAside = Tune.StepAside;
    local v237;

    if v236 or not v235 then
        v237 = v236;
    else
        v237 = nearest(p234, u1.GestureRoom.Far * (p234.rig and (p234.rig.size or 1) or 1), armsMeet);
        local v238 = v237 and (v237.rig and v237.rig.parts) and v237.rig.parts.HumanoidRootPart;

        if v238 then
            local Magnitude = ((v238.Position - v235.Position) * Vector3.new(1, 0, 1)).Magnitude;
            local v239 = armsNeed(p234, v235, v237, v238);
            local v240;

            if Magnitude < Tune.TalkRoom then
                local v241 = (v238.Position - v235.Position) * Vector3.new(1, 0, 1);
                local v242;

                if v241.Magnitude > 0.05 and v235.CFrame.LookVector:Dot(v241.Unit) >= Tune.TalkFacing then
                    v242 = v238.CFrame.LookVector:Dot(-v241.Unit) >= Tune.TalkFacing;
                else
                    v242 = false;
                end;

                v240 = not v242 and 0 or Tune.TalkRoom;
            else
                v240 = 0;
            end;

            local v243 = math.max(v239, v240) - Magnitude + Tune.RoomPast;
            StepAside = math.clamp(v243, Tune.HeadStep, Tune.RoomStepMax);
        else
            v237 = nearest(p234, Tune.TalkRoom, standsStill);
            local v244 = v237 and (v237.rig and v237.rig.parts) and v237.rig.parts.HumanoidRootPart;

            if v244 then
                local v245 = (v244.Position - v235.Position) * Vector3.new(1, 0, 1);
                local v246;

                if v245.Magnitude > 0.05 and v235.CFrame.LookVector:Dot(v245.Unit) >= Tune.TalkFacing then
                    v246 = v244.CFrame.LookVector:Dot(-v245.Unit) >= Tune.TalkFacing;
                else
                    v246 = false;
                end;

                if v246 then
                    StepAside = math.clamp(Tune.TalkRoom - ((v244.Position - v235.Position) * Vector3.new(1, 0, 1)).Magnitude + Tune.RoomPast, Tune.HeadStep, Tune.RoomStepMax);
                else
                    v237 = v236;
                end;
            else
                v237 = v236;
            end;
        end;
    end;

    if not v237 and v235 then
        local v247 = armsOf(p234);
        local v248 = u1.GestureRoom.reached(v247, v235, p234.rig and (p234.rig.size or 1) or 1, p234.dummy, true);

        if v248 then
            local Magnitude = ((v248.Position - v235.Position) * Vector3.new(1, 0, 1)).Magnitude;
            local pos = p234.pos;
            local Position = v248.Position;
            local id = p234.id;
            local v249 = u1.GestureRoom.need(v247, v235.CFrame, p234.rig and (p234.rig.size or 1) or 1, v248.CFrame, 1) - Magnitude + Tune.RoomPast;
            local v250 = roomStep(pos, Position, id, math.clamp(v249, Tune.HeadStep, Tune.RoomStepMax), p234.rig, p234.dummy, nil);

            if not v250 and p234.roomLooks > Tune.RoomFresh then
                p234.roomNone = u67 + Tune.RoomRetry;
            end;

            return v250;
        end;
    end;

    local v251, v252, v253, v254, v255, v256;

    if v237 then
        v251 = v237.pos;
        v252 = v237.id;
        v253 = v237.rig;
        v254 = v237.dummy;
        v255 = p234.id;

        if u3.STEPS_ASIDE[v237.mind.state] then
            local life = p234.life;
            local v257;

            if life == nil or p234.mind.state ~= "Life" then
                v257 = false;
            else
                v257 = (p234.pos.X - life.pos.X) ^ 2 + (p234.pos.Z - life.pos.Z) ^ 2 <= 6.25;
            end;

            local life2 = v237.life;

            if life2 == nil or v237.mind.state ~= "Life" then
                v256 = false;
            else
                v256 = (v237.pos.X - life2.pos.X) ^ 2 + (v237.pos.Z - life2.pos.Z) ^ 2 <= 6.25;
            end;

            if v257 == v256 then
                v256 = v237.id < p234.id;
            end;
        else
            v256 = true;
        end;
    else
        if v235 and Who.count() >= 2 then
            v254, StepAside = puppetPartner(p234, v235);
        else
            v254 = nil;
        end;

        if v254 then
            v255 = u2.hooks.idOf(p234.dummy);
        else
            v255 = v254;
        end;

        if v254 then
            v252 = u2.hooks.idOf(v254);
        else
            v252 = v254;
        end;

        if not (v254 and (v255 and (v252 and v255 ~= v252))) then
            return nil;
        end;

        v251 = v254.rig.parts.HumanoidRootPart.Position;
        v253 = v254.rig;
        v256 = v252 < v255 and true or u67 - (p234.roomPeerSince or u67) > Tune.RoomWait;
    end;

    local v258;

    if v256 then
        v258 = roomStep(p234.pos, v251, v255, StepAside, p234.rig, p234.dummy, v254);

        if not v258 and roomStep(v251, p234.pos, v252, StepAside, v253, v254, p234.dummy) then
            return nil;
        end;
    else
        if roomStep(v251, p234.pos, v252, StepAside, v253, v254, p234.dummy) then
            return nil;
        end;

        v258 = roomStep(p234.pos, v251, v255, StepAside, p234.rig, p234.dummy, v254);
    end;

    if not v258 and p234.roomLooks > Tune.RoomFresh then
        p234.roomNone = u67 + Tune.RoomRetry;
    end;

    return v258;
end;

local function canCarry(p259) -- Line: 683
    -- upvalues: BrainLogic (copy), u67 (ref), Tune (copy)
    local v260 = not (p259.dummy and p259.dummy.cuffed);

    if v260 then
        if BrainLogic.armCount(p259.body.limbs) > 0 then
            v260 = not BrainLogic.legsGone(p259.body);

            if v260 then
                v260 = not (p259.revivedAt and u67 - p259.revivedAt < Tune.RevivedWeak);
            end;
        else
            v260 = false;
        end;
    end;

    return v260;
end;

u3.HANDS_ON = {
    Help = true,
    PairHelp = true,
    HandUp = true,
    Bury = true,
    Revive = true,
    Defib = true
};

function u1.taken(p261) -- Line: 693
    local dummy = p261.dummy;
    local rig = p261.rig;

    return (p261.held or (p261.lifted or dummy and (dummy.onToy or (dummy.eaten or dummy.lifting))) or rig and rig.grips) and true or false;
end;

function u1.limbsFit(p262) -- Line: 700
    -- upvalues: SizeFight (copy)
    local body = p262.body;
    local limbs = body.limbs;
    local v263;

    if p262.startCarry == nil or (limbs.LeftArm <= 0 or limbs.RightArm <= 0) then
        v263 = false;
    else
        v263 = SizeFight.standsOn(body, "LeftLeg") and SizeFight.standsOn(body, "RightLeg");
    end;

    return v263;
end;

u2.limbsFit = u1.limbsFit;
u1.CLIPS_OF = {};
local CarryClips = BrainLogic.CarryClips;
u1.CLIPS_OF.Cradle = {
    CarryClips.Cradle.lift,
    CarryClips.Cradle.carry,
    CarryClips.Cradle.put,
    CarryClips.Cradle.load
};
u1.CLIPS_OF.Pair = {
    CarryClips.Pair.lift,
    CarryClips.Pair.carry,
    CarryClips.Pair.put,
    CarryClips.Pair.load,
    CarryClips.Pair.feetLift,
    CarryClips.Pair.feetCarry,
    CarryClips.Pair.feetPut
};
u1.CLIPS_OF.Support = {};

local function carryFits(p264, p265) -- Line: 708
    -- upvalues: u1 (copy), Tune (copy)
    local v266 = p264.rig and (p264.rig.size or 1) or 1;
    local v267 = p265.rig and p265.rig.size or 1;
    local v268 = u1.limbsFit(p264) and v267 <= v266 * Tune.CarrySizeMax;

    return v268;
end;

local function isBurning(p269) -- Line: 431
    return p269.body.pose.onFire == true;
end;

local function kindOf(p270) -- Line: 403
    -- upvalues: BrainLogic (copy)
    return BrainLogic.kindOf(p270.mind, p270.body);
end;

local function isCorpse(p271) -- Line: 423
    -- upvalues: BrainLogic (copy)
    return BrainLogic.kindOf(p271.mind, p271.body) == "Dead";
end;

local function isZombie(p272) -- Line: 427
    -- upvalues: BrainLogic (copy)
    return BrainLogic.kindOf(p272.mind, p272.body) == "Zombie";
end;

local function upright(p273) -- Line: 479
    -- upvalues: BrainLogic (copy)
    return not p273.mind.grounded and BrainLogic.CalmStates[p273.mind.state] == true;
end;

local function walking(p274) -- Line: 476
    return p274.mind.state == "Wander";
end;

local function isFree(p275) -- Line: 457
    -- upvalues: u1 (copy)
    return u1.freeOf(p275, false);
end;

local function rebuildHash() -- Line: 206
    -- upvalues: u64 (copy), u63 (copy), Tune (copy), u61 (copy)
    for _, v in u64 do
        table.clear(u63[v]);
    end;

    table.clear(u64);
    local CellSize = Tune.CellSize;

    for _, v in u61 do
        local pos = v.pos;
        local Z = pos.Z;
        local v276 = math.floor(pos.X / CellSize) * 100003 + math.floor(Z / CellSize);
        local v277 = v276 - v276 ~= 0 and 0 or v276;
        local v278 = u63[v277];

        if not v278 then
            v278 = {};
            u63[v277] = v278;
        end;

        if #v278 == 0 then
            table.insert(u64, v277);
        end;

        table.insert(v278, v);
    end;
end;

local function reactDelay(p279) -- Line: 258
    -- upvalues: Tune (copy)
    return Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (p279.id * 0.6180339887 % 1);
end;

local function stateOf(p280) -- Line: 435
    return p280.mind.state;
end;

local function aims(p281) -- Line: 315
    local use = p281.use;
    local v282;

    if use == "Hitscan" or (use == "Power" or use == "Projectile") then
        v282 = true;
    elseif use == "Special" then
        v282 = p281.kind ~= nil;
    else
        v282 = false;
    end;

    return v282;
end;

for _, v in CarryClips.Support do
    for _, v2 in v do
        table.insert(u1.CLIPS_OF.Support, v2);
    end;
end;

u1.CLIPS_OF.HandUp = { CarryClips.HandUp.pull, CarryClips.HandUp.rise };
u1.clipsReady = {
    Shoulder = true
};

function u1.readyFor(p283: string) -- Line: 728
    -- upvalues: u1 (copy), Arsenal (copy)
    local v284 = u1.clipsReady[p283];

    if v284 == nil then
        v284 = true;

        for _, v in u1.CLIPS_OF[p283] or {} do
            if v284 then
                v284 = u1.AnimRow.find(v, Arsenal.Tune.Rig) ~= nil;
            end;
        end;

        u1.clipsReady[p283] = v284;
    end;

    return v284;
end;

function u2.carryReady() -- Line: 740
    -- upvalues: u1 (copy)
    for i in u1.CLIPS_OF do
        u1.readyFor(i);
    end;

    return u1.clipsReady;
end;

u1.Deadly = require(script.Parent.Deadly);

function u2.inStray(p285) -- Line: 753
    -- upvalues: u86 (ref)
    for _, v in u86 do
        if p285.X >= v.x0 and (p285.X <= v.x1 and (p285.Z >= v.z0 and p285.Z <= v.z1)) then
            return true;
        end;
    end;

    return false;
end;

local function inHazard(p286) -- Line: 761
    -- upvalues: u2 (copy), u1 (copy)
    return u2.inStray(p286) or u1.Deadly.at(p286) ~= nil;
end;

u2.inHazard = inHazard;

local function nearPlayer(p287) -- Line: 770
    -- upvalues: Tune (copy), u73 (ref), u1 (copy)
    local v288 = Tune.CareNear * Tune.CareNear;
    local pos = u73.pos;

    if pos and (pos.X - p287.X) ^ 2 + (pos.Y - p287.Y) ^ 2 + (pos.Z - p287.Z) ^ 2 <= v288 then
        return true;
    end;

    for _, v in u1.rowOf do
        local pos2 = v.pos;

        if pos2 and (pos2.X - p287.X) ^ 2 + (pos2.Y - p287.Y) ^ 2 + (pos2.Z - p287.Z) ^ 2 <= v288 then
            return true;
        end;
    end;

    return false;
end;

local function wantsPuller(p289) -- Line: 787
    -- upvalues: u1 (copy), nearPlayer (copy)
    local v290;

    if p289.pullNeed == nil or u1.taken(p289) and p289.pinOnly ~= true then
        v290 = false;
    else
        v290 = nearPlayer(p289.pos);
    end;

    return v290;
end;

function u2.tended(p291) -- Line: 792
    -- upvalues: u67 (ref), Tune (copy)
    return u67 - (p291.tendedAt or (-1 / 0)) < Tune.TendRest;
end;

function u2.letGoRest(p292) -- Line: 798
    -- upvalues: u67 (ref), Tune (copy)
    return u67 - (p292.heldAt or (-1 / 0)) < Tune.LetGoRest;
end;

local function wantsHelper(p293: any, p294: boolean?) -- Line: 803
    -- upvalues: u67 (ref), u1 (copy), nearPlayer (copy), BrainLogic (copy), Tune (copy), u2 (copy), u3 (copy)
    if p293.helper or (p293.handUpBy or p293.helpAgainAt and u67 < p293.helpAgainAt) then
        return false;
    end;

    local v295, v296, v297, v298, v299, v300;

    if u1.taken(p293) then
        local v301;

        if p293.pullNeed == nil or u1.taken(p293) and p293.pinOnly ~= true then
            v301 = false;
        else
            v301 = nearPlayer(p293.pos);
        end;

        if v301 then
            if not (p293.ringFight or (BrainLogic.kindOf(p293.mind, p293.body) == "Zombie" or BrainLogic.kindOf(p293.mind, p293.body) == "Dead")) then
                v295 = p293.body.vitals;

                if v295.heartStopped and not v295.zombie then
                    return false;
                end;

                if p293.pullSelf then
                    return false;
                end;

                if p293.laidBy and (p293.mind.laidLeft > 0 and not p293.pullNeed) then
                    return false;
                end;

                if u67 - (p293.heldAt or (-1 / 0)) < Tune.LetGoRest and not p293.pullNeed then
                    return false;
                end;

                if u2.tended(p293) and not p294 then
                    return false;
                end;

                if p293.pullNeed == nil or u1.taken(p293) and p293.pinOnly ~= true then
                    v296 = false;
                else
                    v296 = nearPlayer(p293.pos);
                end;

                if v296 then
                    v297 = p293.pos;

                    return not u2.inStray(v297) and u1.Deadly.at(v297) == nil and true or false;
                end;

                if p293.mind.helped and not p293.mind.grounded then
                    return false;
                end;

                if u3.HELP_STATES[p293.mind.state] == true then
                    v298 = p293.pos;
                    v299 = u2.inStray(v298) or u1.Deadly.at(v298) ~= nil;
                    v300 = not v299;
                else
                    v300 = false;
                end;

                return v300;
            end;
        end;
    elseif not (p293.ringFight or (BrainLogic.kindOf(p293.mind, p293.body) == "Zombie" or BrainLogic.kindOf(p293.mind, p293.body) == "Dead")) then
        v295 = p293.body.vitals;

        if v295.heartStopped and not v295.zombie then
            return false;
        end;

        if p293.pullSelf then
            return false;
        end;

        if p293.laidBy and (p293.mind.laidLeft > 0 and not p293.pullNeed) then
            return false;
        end;

        if u67 - (p293.heldAt or (-1 / 0)) < Tune.LetGoRest and not p293.pullNeed then
            return false;
        end;

        if u2.tended(p293) and not p294 then
            return false;
        end;

        if p293.pullNeed == nil or u1.taken(p293) and p293.pinOnly ~= true then
            v296 = false;
        else
            v296 = nearPlayer(p293.pos);
        end;

        if v296 then
            v297 = p293.pos;

            return not u2.inStray(v297) and u1.Deadly.at(v297) == nil and true or false;
        end;

        if p293.mind.helped and not p293.mind.grounded then
            return false;
        end;

        if u3.HELP_STATES[p293.mind.state] == true then
            v298 = p293.pos;
            v299 = u2.inStray(v298) or u1.Deadly.at(v298) ~= nil;
            v300 = not v299;
        else
            v300 = false;
        end;

        return v300;
    end;

    return false;
end;

local function wantsReviver(p302) -- Line: 845
    -- upvalues: u1 (copy), u67 (ref), Tune (copy), u3 (copy), u2 (copy), nearPlayer (copy)
    if not (p302.reviver or p302.removed) then
        local vitals = p302.body.vitals;
        local v303 = vitals.alive and (vitals.heartStopped and not p302.mind.grounded);

        if v303 then
            if p302.rig == nil then
                v303 = false;
            else
                v303 = p302.rig.mode == "Kinematic";
            end;
        end;

        if not (v303 or (u1.taken(p302) or (p302.ringFight or (p302.burier or u67 < (p302.reviveAgainAt or 0))))) then
            local dummy = p302.dummy;

            if dummy and (dummy.onToy or (dummy.hazard or (dummy.swim or dummy.eaten))) then
                return false;
            end;

            local body = p302.body;
            local vitals2 = body.vitals;

            if vitals2.zombie or (vitals2.noHead or (body.severed.UpperTorso or (vitals2.frozen or (vitals2.onFire or vitals2.alive and not vitals2.heartStopped)))) then
                return false;
            end;

            if not (vitals2.alive or vitals2.deadFor <= Tune.ReviveLooks and u3.Wounds.Defib.causes[vitals2.cause]) then
                return false;
            end;

            local pos = p302.pos;
            local v304 = (not u2.inStray(pos) and u1.Deadly.at(pos) == nil and true or false) and nearPlayer(p302.pos);

            return v304;
        end;
    end;

    return false;
end;

local function danger(p305) -- Line: 866
    -- upvalues: u75 (ref), u74 (ref), Tune (copy), u61 (copy), BrainLogic (copy)
    if u75 or u74 then
        return true;
    end;

    local DangerRadius = Tune.DangerRadius;

    for _, v in u61 do
        if BrainLogic.kindOf(v.mind, v.body) == "Zombie" and (v.pos - p305).Magnitude <= DangerRadius then
            return true;
        end;
    end;

    return false;
end;

local function freeReviver(p306, p307) -- Line: 880
    -- upvalues: u1 (copy), canCarry (copy), Tune (copy), BrainLogic (copy), CrowdThings (copy)
    local v308;

    if p306.task == nil or p306.task.kind ~= "Mourn" then
        v308 = false;
    else
        v308 = p306.task.target == p307;
    end;

    if not (v308 or u1.freeOf(p306, false)) or (p306.mind.armed or (not canCarry(p306) or p306.mind.kindness < Tune.MinKindness)) then
        return false;
    end;

    local limbs = p306.body.limbs;

    if limbs.LeftArm <= 0 or limbs.RightArm <= 0 then
        return false;
    end;

    if v308 and (p306.mind.grounded or BrainLogic.kindOf(p306.mind, p306.body) ~= "Calm") then
        return false;
    end;

    local v309;

    if p307.danger and p306.mind.courage < Tune.DareCourage then
        v309 = false;
    else
        v309 = not CrowdThings.shy(p306, p307);
    end;

    return v309;
end;

local function freeHelper(p310, p311) -- Line: 895
    -- upvalues: u1 (copy), canCarry (copy), Tune (copy), CrowdThings (copy)
    local v312 = u1.freeOf(p310, false) and canCarry(p310);

    if v312 then
        if p310.mind.kindness >= Tune.MinKindness then
            v312 = not (p311 and p311.danger and p310.mind.courage < Tune.DareCourage) and not CrowdThings.shy(p310, p311);
        else
            v312 = false;
        end;
    end;

    return v312;
end;

local function freeAider(p313, p314) -- Line: 901
    -- upvalues: freeReviver (copy)
    local v315;

    if p313.firstAider == true and p313 ~= p314.reviver then
        v315 = freeReviver(p313, p314);
    else
        v315 = false;
    end;

    return v315;
end;

function u1.freePair(p316, p317) -- Line: 913
    -- upvalues: freeHelper (copy), u1 (copy), BrainLogic (copy)
    local v318 = freeHelper(p316, p317) and u1.limbsFit(p316);

    if v318 then
        if p316.mind.armed == true then
            v318 = false;
        else
            v318 = p317 == nil and true or (p317.rig and p317.rig.size or 1) <= (p316.rig and p316.rig.size or 1) * BrainLogic.Tune.PairSizeMax;
        end;
    end;

    return v318;
end;

local function freeMourner(p319) -- Line: 918
    -- upvalues: isFree (copy)
    return isFree(p319);
end;

local function standingLiving(p320) -- Line: 922
    -- upvalues: BrainLogic (copy)
    local v321 = BrainLogic.kindOf(p320.mind, p320.body);
    local v322;

    if v321 == "Dead" or v321 == "Zombie" then
        v322 = false;
    else
        v322 = v321 ~= "Faint";
    end;

    return v322;
end;

u1.crawlFloor = nil;

function u1.floorOf(p323) -- Line: 929
    return p323.pos.Y - (p323.mind.grounded and 0.6 or 3) * (p323.rig and p323.rig.size or 1);
end;

function u1.preyInReach(p324) -- Line: 932
    -- upvalues: BrainLogic (copy), u1 (copy), Tune (copy)
    local v325 = BrainLogic.kindOf(p324.mind, p324.body);
    local v326;

    if v325 == "Dead" or v325 == "Zombie" then
        v326 = false;
    else
        v326 = v325 ~= "Faint";
    end;

    if v326 then
        if u1.crawlFloor == nil then
            v326 = true;
        else
            local v327 = u1.floorOf(p324) - u1.crawlFloor;
            v326 = math.abs(v327) <= Tune.CrawlLevel;
        end;
    end;

    return v326;
end;

local function onItsFeet(p328) -- Line: 936
    -- upvalues: BrainLogic (copy)
    local v329 = BrainLogic.kindOf(p328.mind, p328.body);
    local v330;

    if v329 == "Dead" or v329 == "Zombie" then
        v330 = false;
    else
        v330 = v329 ~= "Faint";
    end;

    if v330 then
        v330 = not p328.mind.grounded;
    end;

    return v330;
end;

local function voiceOf(p331) -- Line: 946
    -- upvalues: u3 (copy)
    return p331.voiceBody or u3.Names.voiceOf(p331.name or "");
end;

local function inTrouble(p332) -- Line: 951
    -- upvalues: BrainLogic (copy)
    local dummy = p332.dummy;
    local v333 = p332.mind.grounded or (p332.held or p332.lifted);

    if not v333 then
        if p332.draggedBy == nil and BrainLogic.kindOf(p332.mind, p332.body) == "Calm" then
            if dummy == nil then
                v333 = false;
            else
                v333 = dummy.onToy ~= nil and not p332.riding or ((dummy.hazard ~= nil or dummy.swim ~= nil) and true or dummy.eaten == true);
            end;
        else
            v333 = true;
        end;
    end;

    return v333;
end;

local function subjectNear(p334) -- Line: 957
    -- upvalues: Tune (copy), u61 (copy), inTrouble (copy)
    local v335 = Tune.SubjectRadius * Tune.SubjectRadius;
    local v336 = nil;

    for _, v in u61 do
        local v337 = v.pos.X - p334.X;
        local v338 = v.pos.Z - p334.Z;
        local v339 = v337 * v337 + v338 * v338;

        if v339 <= v335 and inTrouble(v) then
            v336 = v;
            v335 = v339;
        end;
    end;

    return v336;
end;

u3.SILENT_STATES = {
    Dead = true,
    StandDead = true,
    OutCold = true,
    Faint = true,
    Frozen = true,
    WebRest = true,
    Sink = true
};

local function contextInto(p340: any, p341: any, p342: string?) -- Line: 972
    -- upvalues: u3 (copy), BrainLogic (copy), LifeSpots (copy), u67 (ref), Tune (copy), LineFit (copy), u72 (ref), Memory (copy), Traits (copy), u79 (ref), u101 (ref), u2 (copy)
    local mind = p341.mind;
    local body = p341.body;
    local vitals = body.vitals;
    local pose = body.pose;
    local state = mind.state;
    local dummy = p341.dummy;
    p340.silent = u3.SILENT_STATES[state] == true and true or (not vitals.alive or ((vitals.consciousness == "Out cold" or vitals.frozen == true) and true or (vitals.heartStopped == true and not vitals.zombie or body.severed.Head == true)));
    p340.zombie = vitals.zombie == true and true or BrainLogic.kindOf(p341.mind, p341.body) == "Zombie";
    local v343;

    if dummy then
        v343 = dummy.hazard or nil;
    else
        v343 = nil;
    end;

    p340.hazard = v343;
    p340.ride = p341.riding ~= nil;
    local v344;

    if dummy and (dummy.onToy and not p341.riding) then
        v344 = dummy.onToy;
    else
        v344 = nil;
    end;

    p340.toy = v344;
    local v345;

    if dummy == nil then
        v345 = false;
    else
        v345 = dummy.eaten == true;
    end;

    p340.eaten = v345;
    p340.pinned = false;
    p340.grip = nil;
    p340.held = p341.held == true;
    p340.lifted = p341.lifted == true;
    local v346;

    if vitals.underwater == true or state == "Drown" then
        v346 = true;
    elseif dummy == nil then
        v346 = false;
    else
        v346 = dummy.swim ~= nil;
    end;

    p340.water = v346;
    p340.fire = pose.onFire == true;
    p340.shock = pose.shaking == true;
    p340.won = state == "RingWin";
    p340.carried = p341.draggedBy ~= nil;
    p340.onFeet = not mind.grounded;
    p340.up = p340.onFeet and not (p341.seated or p341.riding) and not p340.carried;
    p340.bleed = vitals.bleed > 0.01;
    local v347 = false;
    local v348 = false;
    local v349 = false;
    local v350 = false;

    for _, v in body.wounds do
        local part = v.part;
        v347 = v.kind == "Pierce" and true or v347;

        if string.find(part, "Arm", 1, true) or string.find(part, "Hand", 1, true) then
            v349 = true;
        elseif string.find(part, "Leg", 1, true) or string.find(part, "Foot", 1, true) then
            v350 = true;
        elseif part == "Head" then
            v348 = true;
        end;
    end;

    local limbOff = body.limbOff;
    local limbBroken = body.limbBroken;
    p340.hole = v347;
    p340.hurtHead = v348;
    p340.hurtArm = v349 or (limbOff.LeftArm or limbOff.RightArm or (limbBroken.LeftArm or limbBroken.RightArm));
    p340.hurtLeg = v350 or (limbOff.LeftLeg or limbOff.RightLeg or (limbBroken.LeftLeg or limbBroken.RightLeg));
    p340.legoff = limbOff.LeftLeg or limbOff.RightLeg;
    p340.lost = p340.legoff or (limbOff.LeftArm or limbOff.RightArm);
    p340.arms = not (limbOff.LeftArm or limbOff.RightArm);
    local v351 = not p340.lost;

    if v351 then
        v351 = not (limbBroken.LeftArm or limbBroken.RightArm or (limbBroken.LeftLeg or limbBroken.RightLeg));
    end;

    p340.whole = v351;
    local v352 = LifeSpots.infoAt(p341.pos);
    p340.map = nil;
    p340.has = nil;
    p340.near = nil;

    if v352 then
        LifeSpots.near(v352, p341.pos, p340.nearSet);
        local has = v352.has;
        local nearSet = p340.nearSet;
        p340.map = v352.key;
        p340.has = has;
        p340.near = nearSet;
    end;

    p340.subjectVoice = nil;
    local task = p341.task;

    if task and (task.target and task.target ~= p341) then
        local target = task.target;
        p340.subjectVoice = target.voiceBody or u3.Names.voiceOf(target.name or "");
    elseif p341.ringWatch then
        local ringWatch = p341.ringWatch;
        local a = ringWatch.a;
        local v353 = a.voiceBody or u3.Names.voiceOf(a.name or "");
        local b = ringWatch.b;

        if v353 ~= (b.voiceBody or u3.Names.voiceOf(b.name or "")) then
            v353 = nil;
        end;

        p340.subjectVoice = v353;
    elseif p341.subject and u67 - (p341.subjectAt or (-1 / 0)) <= Tune.SubjectSeconds then
        local subject = p341.subject;
        p340.subjectVoice = subject.voiceBody or u3.Names.voiceOf(subject.name or "");
    end;

    p340.me = p341.voiceBody or u3.Names.voiceOf(p341.name or "");
    p340.name = LineFit.cleanName(p342);
    p340.third = false;
    p340.phase = task and (mind.taskPhase or "Go") or nil;
    local v354;

    if task == nil or task.kind ~= "Bury" then
        v354 = false;
    else
        v354 = not task.field;
    end;

    p340.yard = v354;
    local v355;

    if task and (task.kind == "Help" or (task.kind == "Bury" or (task.kind == "Revive" or task.kind == "Defib"))) then
        v355 = task.target;
    else
        v355 = nil;
    end;

    local v356;

    if v355 == nil or mind.state ~= task.kind then
        v356 = false;
    else
        v356 = ((v355.pos - p341.pos) * Vector3.new(1, 0, 1)).Magnitude > Tune.SayReach;
    end;

    p340.far = v356;
    local v357;

    if p341.hitAt and u67 - p341.hitAt <= Tune.HitSeconds then
        v357 = p341.hitTopic;
    else
        v357 = nil;
    end;

    p340.hitTopic = v357;
    p340.ptool = u72.topic;
    local v358;

    if p341.subjectAt and u67 - p341.subjectAt <= Tune.SubjectSeconds then
        v358 = p341.eventThing;
    else
        v358 = nil;
    end;

    p340.at = v358;
    p340.fight = p341.foe ~= nil and true or p341.ringFight ~= nil;
    p340.wronged = LineFit.wronged(Memory.recOf(mind, u72.who and u72.who.userId), u67);
    local time = u72.time;
    p340.sky = u72.sky;
    p340.time = time;
    p340.trait = Traits.now(mind, u79);
    p340.topic = nil;
    u101 = u101 * 16807 % 2147483647;
    p340.roll = (u101 - 1) / 2147483646;
    u2.hooks.flags(p341, p340);

    return p340;
end;

local function lineContext(p359: any, p360: string?) -- Line: 1060
    -- upvalues: contextInto (copy), u98 (copy)
    return contextInto(u98, p359, p360);
end;

u2.lineContext = lineContext;

local function cancelChat(p361) -- Line: 1065
    -- upvalues: u67 (ref), Tune (copy), u93 (copy)
    local chat = p361.chat;

    if not chat then
        return;
    end;

    local table_find_ret = table.find(chat.others, p361);

    if table_find_ret then
        table.remove(chat.others, table_find_ret);
        local v362 = u67 + Tune.ChatCooldownMin;
        p361.chat = nil;
        p361.chatAgain = v362;

        return;
    end;

    local b = chat.b;
    chat.a.chat = nil;
    b.chat = nil;
    chat.a.chatAgain = u67 + Tune.ChatCooldownMin;
    chat.b.chatAgain = u67 + Tune.ChatCooldownMin;

    for _, v in chat.others do
        v.chat = nil;
        v.chatAgain = u67 + Tune.ChatCooldownMin;
    end;

    local table_find_ret2 = table.find(u93, chat);

    if table_find_ret2 then
        table.remove(u93, table_find_ret2);
    end;
end;

local function endTask(p363: any, p364: boolean?) -- Line: 1090
    -- upvalues: u1 (copy), u67 (ref), Tune (copy), BrainLogic (copy)
    local task = p363.task;

    if not task then
        return;
    end;

    p363.task = nil;
    local v365;

    if task.kind == "Help" then
        v365 = p363.dummy and u1.Soft.client("MP", "Mirror");
    else
        v365 = false;
    end;

    local v366 = v365 and v365.on and u1.Soft.client("MP", "Assist");

    if v366 then
        v366.done(p363.dummy);
    end;

    local target = task.target;

    if task.dragging then
        p363:stopDrag();
        target.draggedBy = nil;
    end;

    if task.carrying then
        p363:stopCarry();
    end;

    local v367;

    if target.reviver == nil or target.reviver == p363 then
        if target.defibBy == nil then
            v367 = false;
        else
            v367 = target.defibBy ~= p363;
        end;
    else
        v367 = true;
    end;

    if (task.pressed or (task.dragging or (task.carrying or task.ghosted))) and not (v367 or target.removed) then
        target.unghostBy = p363;
        target.unghostAt = u67;
    end;

    if task.kind == "Help" and target.helper == p363 then
        target.helper = nil;
        local v368;

        if p364 then
            v368 = Tune.HelpAgainFine;
        else
            v368 = Tune.HelpAgain;
        end;

        target.helpAgainAt = u67 + v368;
    elseif task.kind == "Bury" and target.burier == p363 then
        target.burier = nil;
        target.buryAgainAt = u67 + Tune.HelpAgain;

        if (p363.mind.taskPhase == nil or p363.mind.taskPhase == "Go") and (BrainLogic.kindOf(target.mind, target.body) == "Dead" and not target.removed) then
            local v369 = (target.buryMissed or 0) + 1;
            local pos = target.pos;
            target.buryMissed = v369;
            target.buryMissAt = pos;
            target.buryAgainAt = u67 + Tune.BuryCantAgain[math.min(v369, #Tune.BuryCantAgain)];
        end;
    elseif task.kind == "Revive" and target.reviver == p363 then
        target.reviver = nil;
        target.reviveAgainAt = u67 + Tune.HelpAgain;
    elseif task.kind == "Defib" and target.defibBy == p363 then
        target.defibBy = nil;
    elseif task.kind == "HandUp" and target.handUpBy == p363 then
        target.handUpBy = nil;
        target.handUpAgainAt = u67 + Tune.HandUpAgain;

        if task.at then
            target.restFrom = u67;
        end;
    end;

    if task.supportOn and target.supportedBy == p363 then
        target.supportedBy = nil;

        if not target.removed then
            target.unghostBy = p363;
            target.unghostAt = u67;
        end;
    end;

    p363.mind.taskDone = false;
    local mind = p363.mind;
    p363.mind.ohNo = false;
    mind.ohNoSeen = false;
end;

local function giveTask(p370, p371) -- Line: 1168
    -- upvalues: u79 (ref), CrowdThings (copy), Chains (copy)
    local ringWatch = p370.ringWatch;

    if ringWatch then
        ringWatch.watchers = ringWatch.watchers - 1;
        p370.ringWatch = nil;
        p370.ringSpot = nil;
    end;

    p370.foe = nil;
    p370.task = p371;
    p370.mind.taskDone = false;
    p370.mind.taskPhase = nil;
    local target = p371.target;

    if u79 and (target and (target.name and CrowdThings.MEETS[p371.kind])) then
        Chains.meet(p370.mind, target.name);

        if p371.kind == "Help" and target.mind then
            Chains.meet(target.mind, p370.name);
        end;
    end;
end;

local function endLife(p372) -- Line: 1185
    -- upvalues: u67 (ref), Tune (copy), u101 (ref)
    local life = p372.life;

    if not life then
        return;
    end;

    if life.spot and life.spot.taken == p372 then
        life.spot.taken = nil;
    end;

    p372.life = nil;
    u101 = u101 * 16807 % 2147483647;
    p372.lifeNext = u67 + Tune.LifeGapMin + (Tune.LifeGapMax - Tune.LifeGapMin) * ((u101 - 1) / 2147483646);
end;

local function safePlace(p373) -- Line: 1207
    -- upvalues: Tune (copy), u1 (copy), u72 (ref), u2 (copy), u85 (ref)
    local ringExit = p373.ringExit;

    if ringExit and (ringExit - p373.pos).Magnitude <= Tune.RingExitNear then
        return ringExit;
    end;

    local threatBy = p373.threatBy;
    local v374 = threatBy and (threatBy.pos and u1.here(threatBy, p373.threatWho)) and threatBy.pos or (u72.pos or p373.pos + Vector3.new(1, 0, 0));
    local v375 = p373.pos - v374;
    local Vector3_new_ret = Vector3.new(v375.X, 0, v375.Z);
    local v376 = Vector3_new_ret.Magnitude < 0.5 and Vector3.new(1, 0, 0) or Vector3_new_ret;
    local math_atan2_ret = math.atan2(v376.Z, v376.X);
    local Magnitude = v376.Magnitude;
    local v377 = u2.hooks.floorAt(p373.pos);

    for _, v in { Tune.SafeDistance, Tune.SafeDistance / 2 } do
        local v378 = v;

        for i = 0, 11 do
            local v379 = math.ceil(i / 2) * (i % 2 == 1 and 1 or -1) * 0.5235987755982988;
            local pos = p373.pos;
            local math_cos_ret = math.cos(math_atan2_ret + v379);
            local math_sin_ret = math.sin(math_atan2_ret + v379);
            local v380 = pos + Vector3.new(math_cos_ret, 0, math_sin_ret) * v378;
            local lanePick = u2.lanePick;

            if lanePick then
                v380 = lanePick(v380);
            end;

            local Magnitude2 = Vector3.new(v380.X - v374.X, 0, v380.Z - v374.Z).Magnitude;
            local v381 = Vector3.new(v380.X - p373.pos.X, 0, v380.Z - p373.pos.Z).Magnitude > Tune.SafeReach;
            local v382 = u2.hooks.floorAt(v380);
            local v383;

            if v377 == nil or v382 == nil then
                v383 = false;
            else
                v383 = v382 < v377 - Tune.SafeDrop;
            end;

            if not (Magnitude >= Magnitude2 or (v381 or v383) or (u2.inStray(v380) or u1.Deadly.at(v380) ~= nil or u85 and u85(v380) or not u2.hooks.spotClear(v380))) then
                return v380;
            end;

            local _ = i;
        end;
    end;

    return nil;
end;

local function graveSlot() -- Line: 1247
    -- upvalues: u89 (ref), u90 (ref), Tune (copy)
    local v384 = u90 % Tune.MaxGraves;
    u90 = u90 + 1;
    local math_floor_ret = math.floor(v384 / Tune.GraveRows);
    local v385 = (Tune.GraveRows - 1) / 2;

    return u89.pos + Vector3.new((v384 % Tune.GraveRows - v385) * Tune.GraveSpacing, 0, (math_floor_ret - v385) * Tune.GraveSpacing);
end;

function u2.inSight(p386: vector) -- Line: 1259
    -- upvalues: u72 (ref), Tune (copy)
    local v387 = u72.eye or u72.pos;
    local dir = u72.dir;

    if not (v387 and dir) then
        return false;
    end;

    local v388 = p386 - v387;
    local Magnitude = v388.Magnitude;

    return Magnitude < 0.5 and true or v388:Dot(dir) / Magnitude >= Tune.StrayViewCos;
end;

local function sendStray(p389: any, p390: function?) -- Line: 1270
    -- upvalues: u1 (copy), canCarry (copy), u67 (ref), Tune (copy), u86 (ref), Tune2 (copy), CrowdThings (copy), Fear (copy), u79 (ref), cancelChat (copy), giveTask (copy)
    if not u1.freeOf(p389, false) or (p389.ringWatch or (not canCarry(p389) or (p389.mind.armed or p389.strayAfter and u67 < p389.strayAfter))) then
        return false;
    end;

    local pos = p389.pos;
    local StrayReach = Tune.StrayReach;
    local v391 = nil;

    for _, v in u86 do
        local math_clamp_ret = math.clamp(pos.X, v.x0, v.x1);
        local math_clamp_ret2 = math.clamp(pos.Z, v.z0, v.z1);
        local math_sqrt_ret = math.sqrt((math_clamp_ret - pos.X) * (math_clamp_ret - pos.X) + (math_clamp_ret2 - pos.Z) * (math_clamp_ret2 - pos.Z));

        if math_sqrt_ret < StrayReach and (Tune2.OhNoReach + 1 < math_sqrt_ret and (math.abs(pos.Y - v.surface) <= Tune.StrayHeight and (#CrowdThings.fears <= 0 or not Fear.at(CrowdThings.fears, p389.id, Vector3.new(math_clamp_ret, pos.Y, math_clamp_ret2), u67, 0, u79)))) then
            v391 = v;
            StrayReach = math_sqrt_ret;
        end;
    end;

    if not v391 then
        return false;
    end;

    local math_clamp_ret = math.clamp(pos.X, v391.x0, v391.x1);
    local math_clamp_ret2 = math.clamp(pos.Z, v391.z0, v391.z1);
    local Vector3_new_ret = Vector3.new(math_clamp_ret, pos.Y, math_clamp_ret2);

    if p390 and not p390(Vector3_new_ret) then
        return false;
    end;

    local v392 = Vector3_new_ret + (Vector3_new_ret - pos).Unit * Tune.StrayInside;
    local math_clamp_ret3 = math.clamp(v392.X, v391.x0, v391.x1);
    local Y = pos.Y;
    local math_clamp_ret4 = math.clamp(v392.Z, v391.z0, v391.z1);
    local Vector3_new_ret2 = Vector3.new(math_clamp_ret3, Y, math_clamp_ret4);
    cancelChat(p389);
    giveTask(p389, {
        kind = "Stray",
        target = p389,
        pos = Vector3_new_ret2,
        edge = Vector3_new_ret,
        zone = v391.kind
    });
    p389.mind.taskDone = false;

    return true;
end;

u2.sendStray = sendStray;

local function maybeStray() -- Line: 1303
    -- upvalues: u67 (ref), u87 (ref), u86 (ref), u72 (ref), u61 (copy), u101 (ref), Tune (copy), u2 (copy), sendStray (copy)
    if u67 >= u87 and (#u86 ~= 0 and u72.pos) then
        local v393 = 0;

        for _, v in u61 do
            if v.task and v.task.kind == "Stray" then
                v393 = v393 + 1;
            end;
        end;

        if v393 <= 0 then
            local v394 = #u61;
            u101 = u101 * 16807 % 2147483647;
            local math_floor_ret = math.floor((u101 - 1) / 2147483646 * v394);

            for i = 1, v394 do
                local v395 = u61[(math_floor_ret + i) % v394 + 1];

                if (v395.pos - u72.pos).Magnitude <= Tune.StrayWatch and (u2.inSight(v395.pos) and sendStray(v395, u2.inSight)) then
                    u101 = u101 * 16807 % 2147483647;
                    u87 = u67 + Tune.StrayEveryMin + (Tune.StrayEveryMax - Tune.StrayEveryMin) * ((u101 - 1) / 2147483646);

                    return;
                end;

                local _ = i;
            end;
        end;
    end;
end;

local function sendReviver(p396) -- Line: 1344
    -- upvalues: wantsReviver (copy), cancelChat (copy), danger (copy), CrowdThings (copy), nearest (copy), Tune (copy), freeReviver (copy), endTask (copy), giveTask (copy), wake (copy)
    if not wantsReviver(p396) then
        return false;
    end;

    cancelChat(p396);
    p396.danger = danger(p396.pos);
    local v397 = CrowdThings.prefer(p396, nearest(p396, Tune.ReviveRadius, freeReviver), Tune.ReviveRadius, freeReviver);

    if not v397 then
        return false;
    end;

    if v397.task then
        endTask(v397);
    end;

    cancelChat(v397);
    giveTask(v397, {
        kind = "Revive",
        ghosted = true,
        target = p396
    });
    p396.reviver = v397;
    p396.unghostBy = nil;
    p396:setGhost(true);
    wake(v397, Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (v397.id * 0.6180339887 % 1));

    return true;
end;

local function sendAider(p398) -- Line: 1372
    -- upvalues: FirstAidMath (copy), nearest (copy), freeAider (copy), endTask (copy), cancelChat (copy), giveTask (copy), wake (copy), Tune (copy)
    local reviver = p398.reviver;

    if p398.defibBy or (p398.removed or not (reviver and (not reviver.firstAider and (p398.shocks or 0) < FirstAidMath.Shock.max))) then
        return false;
    end;

    local _, v399 = p398.body:cprHope();

    if not v399 then
        return false;
    end;

    local v400 = nearest(p398, FirstAidMath.Tune.Radius, freeAider);

    if not v400 then
        return false;
    end;

    if v400.task then
        endTask(v400);
    end;

    cancelChat(v400);
    giveTask(v400, {
        kind = "Defib",
        ghosted = true,
        target = p398
    });
    p398.defibBy = v400;
    p398.unghostBy = nil;
    p398:setGhost(true);
    wake(v400, Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (v400.id * 0.6180339887 % 1));

    return true;
end;

CrowdThings._bind({
    Crowd = u2,
    agents = u61,
    turns = u80,
    dice = dice,
    nearest = nearest,
    wake = wake,
    reactDelay = reactDelay,
    aims = aims,
    threat = threat,
    sees = sees,
    isZombie = isZombie,
    isFree = isFree,
    isBurning = isBurning,
    kindOf = kindOf,
    endLife = endLife,
    U2 = u1,

    now = function() -- Line: 1403, Name: now
        -- upvalues: u67 (ref)
        return u67;
    end,

    player = function() -- Line: 1406, Name: player
        -- upvalues: u72 (ref)
        return u72;
    end,

    others = function() -- Line: 1409, Name: others
        -- upvalues: u79 (ref)
        return u79;
    end,

    keepOut = function() -- Line: 1412, Name: keepOut
        -- upvalues: u85 (ref)
        return u85;
    end,

    lifeOn = function() -- Line: 1415, Name: lifeOn
        -- upvalues: u97 (ref)
        return u97;
    end
});

local function nextLine(p401: table) -- Line: 1421
    -- upvalues: u95 (copy), u101 (ref)
    local v402 = u95[p401];

    if not v402 then
        local v403 = {};

        for i = 1, #p401 do
            v403[i] = i;
            local _ = i;
        end;

        for i = #v403, 2, -1 do
            u101 = u101 * 16807 % 2147483647;
            local v404 = math.floor((u101 - 1) / 2147483646 * i) + 1;
            local v405 = v403[i];
            v403[i] = v403[v404];
            v403[v404] = v405;
            local _ = i;
        end;

        v402 = {
            at = 0,
            order = v403
        };
        u95[p401] = v402;
    end;

    v402.at = v402.at % #v402.order + 1;

    return p401[v402.order[v402.at]];
end;

u2.nextLine = nextLine;

local function leaveTask(p406: any, p407: boolean?) -- Line: 1446
    -- upvalues: BrainLogic (copy), u3 (copy), Tune (copy), nextLine (copy), DummyLines (copy), CrowdThings (copy), endTask (copy)
    local task = p406.task;
    local target = task.target;
    local v408 = p406.mind.taskPhase == nil and true or p406.mind.taskPhase == "Go";
    local v409 = not target.removed and BrainLogic.kindOf(target.mind, target.body) ~= "Dead";

    if v409 then
        local v410 = BrainLogic.kindOf(target.mind, target.body) == "Zombie";
        v409 = not v410;
    end;

    local v411;

    if task.kind == "Help" then
        v411 = v409 and not (task.dragging or (task.carrying or task.supportOn));

        if v411 then
            if BrainLogic.kindOf(target.mind, target.body) == "Calm" then
                v411 = not u3.HELP_STATES[target.mind.state] and not target.pullNeed;
            else
                v411 = false;
            end;
        end;
    else
        v411 = false;
    end;

    if not v409 then
        if task.kind == "Revive" then
            v409 = not target.removed and BrainLogic.kindOf(target.mind, target.body) ~= "Zombie" and target.body.vitals.deadFor <= Tune.ReviveLooks;
        else
            v409 = false;
        end;
    end;

    local v412;

    if task.kind == "Bury" then
        v412 = not target.removed and BrainLogic.kindOf(target.mind, target.body) == "Dead";
    else
        v412 = false;
    end;

    if ((task.kind == "Help" or task.kind == "Revive") and v409 or v412) and not (not v408 or p407 or (BrainLogic.kindOf(p406.mind, p406.body) == "Dead" or (BrainLogic.kindOf(p406.mind, p406.body) == "Zombie" or p406.mind.grounded))) then
        local v413 = v411 and "HelpOff" or (v412 and "BuryCant" or "HelpCant");
        p406:speak(v411 and "Relief" or (v412 and "Bury" or "Shock"), nextLine(DummyLines.Topics[v413]), target.name, 2.2, nil, v413, CrowdThings.known(p406));
    end;

    endTask(p406, v411 and v408);
end;

function u1.grieve(p414, p415) -- Line: 1469
    -- upvalues: u67 (ref), Tune (copy), cancelChat (copy), u61 (copy)
    if not p414 then
        for _, v in u61 do
            if v.griefFor == p415 then
                v.griefFor = nil;
                v.griefUntil = nil;
            end;
        end;

        return;
    end;

    local v416 = u67 + Tune.GriefSeconds;
    p414.griefFor = p415;
    p414.griefUntil = v416;

    if p414.chat then
        cancelChat(p414);
    end;
end;

function u1.grieves(p417) -- Line: 1483
    -- upvalues: u67 (ref)
    return u67 < (p417.griefUntil or 0);
end;

function u1.helpTurn(p418, p419) -- Line: 1489
    -- upvalues: u79 (ref), BrainLogic (copy), u1 (copy), sendReviver (copy), u61 (copy), Tune (copy), giveTask (copy), wake (copy)
    if not u79 or p418.task or (BrainLogic.kindOf(p418.mind, p418.body) == "Dead" or (BrainLogic.kindOf(p418.mind, p418.body) == "Zombie" or (p418.mind.grounded or p419.removed) or BrainLogic.kindOf(p419.mind, p419.body) ~= "Dead")) then
        return;
    end;

    u1.grieve(p418, p419);

    if not p419.reviver then
        sendReviver(p419);
    end;

    if p418.task or p419.reviver == p418 then
        return;
    end;

    local v420 = 0;

    for _, v in u61 do
        if v.task and (v.task.kind == "Mourn" and v.task.target == p419) then
            v420 = v420 + 1;
        end;
    end;

    if v420 < Tune.MaxMourners then
        giveTask(p418, {
            kind = "Mourn",
            target = p419
        });
        wake(p418, Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (p418.id * 0.6180339887 % 1));
    end;
end;

local assign = require(script.Parent.CrowdAssign).bind({
    Crowd = u2,
    U2 = u1,
    T = Tune,
    K = u3,
    Things = CrowdThings,
    agents = u61,
    fights = u84,
    BrainLogic = BrainLogic,
    Fear = Fear,
    FirstAidMath = FirstAidMath,
    Treat = Treat,
    dice = dice,

    state = function() -- Line: 1516, Name: state
        -- upvalues: u67 (ref), u79 (ref), u85 (ref), u78 (ref), u75 (ref), u89 (ref)
        return u67, u79, u85, u78, u75, u89;
    end,

    brawlFoe = function(p421) -- Line: 940, Name: brawlFoe
        -- upvalues: BrainLogic (copy)
        local v422;

        if BrainLogic.kindOf(p421.mind, p421.body) == "Dead" then
            v422 = false;
        else
            v422 = not p421.mind.grounded;
        end;

        return v422;
    end,

    canCarry = canCarry,

    countTasks = function(p423: string) -- Line: 1197, Name: countTasks
        -- upvalues: u61 (copy)
        local v424 = 0;

        for _, v in u61 do
            if v.task and v.task.kind == p423 then
                v424 = v424 + 1;
            end;
        end;

        return v424;
    end,

    danger = danger,

    freeCarrier = function(p425, p426) -- Line: 908, Name: freeCarrier
        -- upvalues: u1 (copy), canCarry (copy), CrowdThings (copy)
        local v427 = u1.freeOf(p425, false) and canCarry(p425) and not CrowdThings.shy(p425, p426);

        return v427;
    end,

    freeHelper = freeHelper,

    freeKit = function(p428, p429) -- Line: 904, Name: freeKit
        -- upvalues: freeHelper (copy)
        local v430;

        if p428.firstAider == true then
            v430 = freeHelper(p428, p429);
        else
            v430 = false;
        end;

        return v430;
    end,

    giveTask = giveTask,
    graveSlot = graveSlot,
    inHazard = inHazard,
    isCorpse = isCorpse,
    isFree = isFree,
    isZombie = isZombie,
    kindOf = kindOf,
    leaveTask = leaveTask,
    maybeStray = maybeStray,
    nearPlayer = nearPlayer,
    nearest = nearest,
    reactDelay = reactDelay,

    ringSpot = function(p431) -- Line: 1321, Name: ringSpot
        -- upvalues: WalkLogic (copy), Tune (copy), u2 (copy)
        local ring = p431.ring;
        local center = ring.center;

        if not p431.spots then
            local half = ring.half;
            local v432 = ring.foot or {
                x0 = center.X - half,
                x1 = center.X + half,
                z0 = center.Z - half,
                z1 = center.Z + half
            };
            local exit = ring.exit;
            local v433;

            if exit then
                v433 = exit.X;
            else
                v433 = exit;
            end;

            if exit then
                exit = exit.Z;
            end;

            p431.spots = WalkLogic.aroundRect(v432, Tune.RingWatchGap, Tune.RingSpots, v433, exit);
            p431.spotAt = 0;
        end;

        local spots = p431.spots;
        local v434;

        if #spots % Tune.RingSpotStep == 0 then
            v434 = Tune.RingSpotStep + 1;
        else
            v434 = Tune.RingSpotStep;
        end;

        while p431.spotAt < #spots do
            p431.spotAt = p431.spotAt + 1;
            local v435 = spots[p431.spotAt * v434 % #spots + 1];
            local Vector3_new_ret = Vector3.new(v435.x, center.Y, v435.z);

            if u2.hooks.spotClear(Vector3_new_ret) then
                return Vector3_new_ret;
            end;
        end;

        return nil;
    end,

    safePlace = safePlace,
    sendAider = sendAider,
    sendReviver = sendReviver,
    stateOf = stateOf,

    upInArrest = function(p436) -- Line: 840, Name: upInArrest
        local vitals = p436.body.vitals;
        local v437 = vitals.alive and (vitals.heartStopped and not p436.mind.grounded);

        if v437 then
            if p436.rig == nil then
                v437 = false;
            else
                v437 = p436.rig.mode == "Kinematic";
            end;
        end;

        return v437;
    end,

    wake = wake,
    wantsHelper = wantsHelper
}).assign;

local function trySay(p438: any, p439: string, p440: string?, p441: string?, u442: string?) -- Line: 1546
    -- upvalues: DummyLines (copy), u3 (copy), u1 (copy), Tune (copy), u94 (copy), u67 (ref), contextInto (copy), u98 (copy), LineFit (copy), nextLine (copy), CrowdThings (copy)
    if not (DummyLines.list(p439, p440) and (p440 or not (u3.GRIEF_HUSH[p439] and u1.grieves(p438)))) then
        return false;
    end;

    local Z = p438.pos.Z;
    local SpeechGroup = Tune.SpeechGroup;
    local v443 = math.floor(p438.pos.X / SpeechGroup) * 100003 + math.floor(Z / SpeechGroup);
    local v444 = v443 - v443 ~= 0 and 0 or v443;
    local v445 = u94[v444];

    if not v445 then
        v445 = {
            untilAt = 0,
            urgent = false
        };
        u94[v444] = v445;
    end;

    local v446 = u3.URGENT[p439] == true;

    if u67 < v445.untilAt and (not v446 or v445.urgent) then
        if v446 then
            p438.mind.sayIn = math.min(p438.mind.sayIn, Tune.Retry);
        end;

        return false;
    end;

    local v447 = contextInto(u98, p438, p441);
    local v448 = LineFit.choose(p439, p440, v447, nextLine);

    if not v448 then
        return false;
    end;

    if string.find(v448, "{player}", 1, true) then
        if not u442 then
            return false;
        end;

        v448 = string.gsub(v448, "{player}", function() -- Line: 1568
            -- upvalues: u442 (copy)
            return u442;
        end);
    end;

    local math_clamp_ret = math.clamp(#v448 / Tune.CharsPerSecond, Tune.SpeechMinSeconds, Tune.SpeechMaxSeconds);
    v445.untilAt = u67 + math_clamp_ret;
    v445.urgent = v446;
    p438:speak(p439, v448, v447.name, math_clamp_ret, nil, p440, CrowdThings.known(p438));
    p438.mind.saidTopic = p440;

    return true;
end;

u2.trySay = trySay;

function u2.fitLine(p449: any, p450: string, p451: string, p452: string?) -- Line: 1582
    -- upvalues: LineFit (copy), contextInto (copy), u98 (copy), nextLine (copy)
    return LineFit.fit(p450, p451, p452, contextInto(u98, p449, p452), nextLine);
end;

local function freeSeat(p453) -- Line: 1588
    -- upvalues: Tune (copy), u82 (ref), u2 (copy), u85 (ref)
    local v454 = nil;
    local v455 = Tune.SeatRange * Tune.SeatRange;
    local v456;

    if p453.rig == nil then
        v456 = false;
    else
        v456 = (p453.rig.size or 1) ~= 1;
    end;

    for _, v in u82 do
        local v457 = v.front.X - p453.pos.X;
        local v458 = v.front.Z - p453.pos.Z;
        local v459 = v457 * v457 + v458 * v458;

        if v459 < v455 and not (v.user or (not u2.hooks.seatAlive(v.part) or v.clip and (v456 or u85 and u85(v.front)))) then
            v454 = v;
            v455 = v459;
        end;
    end;

    return v454;
end;

local function leaveSeat(p460) -- Line: 1602
    local seat = p460.seat;

    if seat then
        seat.user = nil;
        p460.seat = nil;

        if p460.seated then
            p460.seated = false;
            p460:leaveSeat();
        end;
    end;
end;

local function lifeSpot(p461: any, p462: string) -- Line: 1618
    -- upvalues: LifeSpots (copy), Tune (copy), u67 (ref), Fear (copy), CrowdThings (copy), u79 (ref), u101 (ref), u85 (ref), u2 (copy), u61 (copy)
    local v463 = LifeSpots.infoAt(p461.pos);

    if not v463 then
        return nil;
    end;

    local v464 = p462 == "View" and "View" or "Watch";
    local v465 = Tune.LifeReach * Tune.LifeReach;
    local v466 = (1 / 0);
    local v467 = nil;

    for _, v in v463.spots do
        if v.kind == v464 and not (v.taken or ((v.blockedUntil or 0) > u67 or (math.abs(v.pos.Y - p461.pos.Y) > Tune.LifeLevel or Fear.at(CrowdThings.fears, p461.id, v.look, u67, 0, u79)))) then
            local v468 = v.pos.X - p461.pos.X;
            local v469 = v.pos.Z - p461.pos.Z;
            local v470 = v468 * v468 + v469 * v469;
            u101 = u101 * 16807 % 2147483647;
            local v471 = v470 * ((u101 - 1) / 2147483646 * 1.2 + 0.4);

            if v470 <= v465 and v471 < v466 then
                v467 = v;
                v466 = v471;
            end;
        end;
    end;

    if v467 and (u85 and u85(v467.pos) or not u2.hooks.spotClear(v467.pos)) then
        v467.blockedUntil = u67 + 60;

        return nil;
    end;

    if v467 then
        for _, v in u61 do
            local v472 = v.pos.X - v467.pos.X;
            local v473 = v.pos.Z - v467.pos.Z;

            if v ~= p461 and v472 * v472 + v473 * v473 < Tune.LifeSpotBusy * Tune.LifeSpotBusy then
                v467.blockedUntil = u67 + 8;

                return nil;
            end;
        end;
    end;

    return v467;
end;

local function deckSpot(p474) -- Line: 1655
    -- upvalues: Tune (copy), u2 (copy), u67 (ref), u101 (ref), u61 (copy)
    local v475 = Tune.LifeReach * Tune.LifeReach;
    local v476 = (1 / 0);
    local v477 = nil;

    for _, v in u2.hooks.deckSpots() do
        local v478 = v.pos.Y - p474.pos.Y;

        if Tune.LifeLevel < v478 and (v478 <= Tune.LifeDeckUp and (not v.taken and (v.blockedUntil or 0) <= u67)) then
            local v479 = v.pos.X - p474.pos.X;
            local v480 = v.pos.Z - p474.pos.Z;
            local v481 = v479 * v479 + v480 * v480;
            u101 = u101 * 16807 % 2147483647;
            local v482 = v481 * ((u101 - 1) / 2147483646 * 1.2 + 0.4);

            if v481 <= v475 and v482 < v476 then
                v477 = v;
                v476 = v482;
            end;
        end;
    end;

    if v477 then
        for _, v in u61 do
            local v483 = v.pos.X - v477.pos.X;
            local v484 = v.pos.Z - v477.pos.Z;

            if v ~= p474 and (v483 * v483 + v484 * v484 < Tune.LifeSpotBusy * Tune.LifeSpotBusy and math.abs(v.pos.Y - v477.pos.Y) <= Tune.LifeLevel) then
                v477.blockedUntil = u67 + 8;

                return nil;
            end;
        end;
    end;

    return v477;
end;

local function peopleCount() -- Line: 1681
    -- upvalues: u61 (copy)
    local v485 = 0;

    for _, v in u61 do
        if v.life and v.life.kind == "People" then
            v485 = v485 + 1;
        end;
    end;

    return v485;
end;

local function startLife(p486: any, p487: string, p488: any, p489: any, p490: any, p491: number?) -- Line: 1691
    -- upvalues: Tune (copy), u67 (ref), u101 (ref), Traits (copy), u79 (ref)
    local v492;

    if p488 and p488.rise then
        v492 = Tune.LifeDeck;
    elseif p487 == "View" then
        v492 = Tune.LifeView;
    elseif p487 == "People" then
        v492 = Tune.LifePeople;
    else
        v492 = Tune.LifeWatch;
    end;

    local v493 = {
        kind = p487,
        spot = p488,
        pos = p489,
        look = p490
    };
    local v494;

    if p488 then
        v494 = p488.thing;
    else
        v494 = p488;
    end;

    v493.thing = v494;

    if not p491 then
        u101 = u101 * 16807 % 2147483647;
        p491 = (v492[1] + (v492[2] - v492[1]) * ((u101 - 1) / 2147483646)) * (p487 ~= "Watch" and 1 or Traits.get(Traits.now(p486.mind, u79), "watchLong", 1));
    end;

    v493.untilAt = u67 + p491;
    v493.beat = p486.id * 7.31 % 23;
    p486.life = v493;

    if p488 then
        p488.taken = p486;
    end;
end;

function u1.graveLife(p495: any, p496: any, p497: vector, p498: number, p499: string) -- Line: 1711
    -- upvalues: u67 (ref), Tune (copy), u101 (ref), startLife (copy)
    local v500 = p495.life and p495.life;

    if v500 then
        if v500.spot and v500.spot.taken == p495 then
            v500.spot.taken = nil;
        end;

        p495.life = nil;
        u101 = u101 * 16807 % 2147483647;
        p495.lifeNext = u67 + Tune.LifeGapMin + (Tune.LifeGapMax - Tune.LifeGapMin) * ((u101 - 1) / 2147483646);
    end;

    startLife(p495, "Grave", nil, p497, p496.pos, p498);
    local life = p495.life;
    local name = p496.name;
    local field = p496.field;
    life.grave = p496;
    life.words = p499;
    life.name = name;
    life.field = field;
end;

local function chooseLife(p501) -- Line: 1720
    -- upvalues: Tune (copy), Who (copy), u73 (ref), Traits (copy), u79 (ref), Memory (copy), u61 (copy), u82 (ref), freeSeat (copy), u78 (ref), CrowdThings (copy), Chains (copy), u101 (ref), u67 (ref), u1 (copy), Tune2 (copy), deckSpot (copy), startLife (copy), lifeSpot (copy), u85 (ref)
    local LifeWeights = Tune.LifeWeights;
    local v502 = Who.crowdFor(p501.pos, u73);
    local pos = v502.pos;
    local v503 = Traits.now(p501.mind, u79);
    local v504 = Memory.attitude(p501.mind, u79, v502.who and v502.who.userId);
    local v505 = LifeWeights.Watch * Traits.get(v503, "watch", 1);
    local v506 = LifeWeights.People * Traits.get(v503, "people", 1) * Memory.get(v504, "people", 1);
    local v507;

    if pos == nil or (v506 <= 0 or (pos - p501.pos).Magnitude > Tune.LifePeopleRange) then
        v507 = false;
    else
        local v508 = 0;

        for _, v in u61 do
            if v.life and v.life.kind == "People" then
                v508 = v508 + 1;
            end;
        end;

        if v508 < Tune.LifePeopleMax then
            v507 = true;
        else
            v507 = false;
        end;
    end;

    local v509;

    if #u82 > 0 then
        v509 = freeSeat(p501);
    else
        v509 = nil;
    end;

    local v510;

    if u79 and (u78 and #CrowdThings.graves > 0) then
        v510 = Chains.visit(p501.mind, CrowdThings.graves, p501.pos, CrowdThings.graveBusy);
    else
        v510 = nil;
    end;

    u101 = u101 * 16807 % 2147483647;
    local v511 = (u101 - 1) / 2147483646 * (v505 + LifeWeights.View + LifeWeights.None + LifeWeights.Deck + (not v507 and 0 or v506) + (not v509 and 0 or LifeWeights.Sit) + (not v510 and 0 or LifeWeights.Grave));
    u101 = u101 * 16807 % 2147483647;
    p501.lifeNext = u67 + Tune.LifeGapMin + (Tune.LifeGapMax - Tune.LifeGapMin) * ((u101 - 1) / 2147483646);

    if v510 then
        if v511 < LifeWeights.Grave then
            p501.mind.visited = p501.mind.visited or {};
            p501.mind.visited[v510.name] = true;
            local v512 = CrowdThings.graveStand(v510, p501.pos);
            u1.graveLife(p501, v510, v512, Chains.seconds(Chains.Tune.Visit, p501.mind.chatty) + (v512 - p501.pos).Magnitude / Tune2.Walk, "GraveVisit");

            return;
        end;

        v511 = v511 - LifeWeights.Grave;
    end;

    if v511 < LifeWeights.Deck then
        local v513 = deckSpot(p501);

        if v513 then
            startLife(p501, "View", v513, v513.pos, v513.look);
        end;

        return;
    end;

    local v514 = v511 - LifeWeights.Deck;

    if v514 < v505 + LifeWeights.View then
        local v515 = lifeSpot(p501, v514 < v505 and "Watch" or "View");

        if v515 then
            startLife(p501, v515.kind, v515, v515.pos, v515.look);
        end;

        return;
    end;

    local v516 = v514 - (v505 + LifeWeights.View);

    if v507 then
        if v516 < v506 then
            local pos2 = p501.pos;
            local v517 = p501.pos - pos;
            local Vector3_new_ret = Vector3.new(v517.X, 0, v517.Z);
            local v518 = Memory.get(v504, "peopleNear", 30);

            if Vector3_new_ret.Magnitude > v518 + 10 then
                local v519 = pos + Vector3_new_ret.Unit * v518;

                if not (u85 and u85(v519)) then
                    pos2 = Vector3.new(v519.X, p501.pos.Y, v519.Z);
                end;
            end;

            startLife(p501, "People", nil, pos2, pos);

            return;
        end;

        v516 = v516 - v506;
    end;

    if v509 and v516 < LifeWeights.Sit then
        p501.mind.calm = "Sit";
        p501.lifeNext = u67 + 45;
    end;
end;

local function assignLife() -- Line: 1790
    -- upvalues: u61 (copy), u67 (ref), BrainLogic (copy), Tune (copy), u101 (ref), LifeLogic (copy), u2 (copy), u1 (copy), chooseLife (copy)
    for _, v in u61 do
        local life = v.life;
        local mind = v.mind;

        if life then
            if u67 >= life.untilAt or (v.task or (v.chat or (v.ringFight or (v.ringWatch or (BrainLogic.kindOf(v.mind, v.body) ~= "Calm" or (mind.grounded or (mind.panicLeft > 0 or (v.held or v.removed)))))))) then
                local life2 = v.life;

                if life2 then
                    if life2.spot and life2.spot.taken == v then
                        life2.spot.taken = nil;
                    end;

                    v.life = nil;
                    u101 = u101 * 16807 % 2147483647;
                    v.lifeNext = u67 + Tune.LifeGapMin + (Tune.LifeGapMax - Tune.LifeGapMin) * ((u101 - 1) / 2147483646);
                end;
            elseif not (mind.state ~= "Life" or not (mind.lifeStay or (v.pos.X - life.pos.X) ^ 2 + (v.pos.Z - life.pos.Z) ^ 2 <= LifeLogic.Tune.Arrive ^ 2 and math.abs(v.pos.Y - life.pos.Y) <= Tune.LifeLevel) or (life.kind == "Grave" or not u2.hooks.lookAway(v, u67))) then
                if life.spot then
                    life.spot.blockedUntil = u67 + 300;
                end;

                local life2 = v.life;

                if life2 then
                    if life2.spot and life2.spot.taken == v then
                        life2.spot.taken = nil;
                    end;

                    v.life = nil;
                    u101 = u101 * 16807 % 2147483647;
                    v.lifeNext = u67 + Tune.LifeGapMin + (Tune.LifeGapMax - Tune.LifeGapMin) * ((u101 - 1) / 2147483646);
                end;
            end;
        elseif v.lifeNext then
            if u67 >= v.lifeNext and (u1.freeOf(v, false) and not (v.ringWatch or mind.state ~= "Idle" and mind.state ~= "Wander")) then
                chooseLife(v);
            end;
        else
            u101 = u101 * 16807 % 2147483647;
            v.lifeNext = u67 + Tune.LifeGapMax * 2 * ((u101 - 1) / 2147483646);
        end;
    end;
end;

local function watches(p520, p521) -- Line: 1816
    -- upvalues: Tune (copy)
    local life = p520.life;
    local v522;

    if life == nil or p521.kind ~= "Toy" and p521.kind ~= "Sight" or (life.thing == nil or p521.thing ~= life.thing) then
        v522 = false;
    else
        v522 = (p521.pos - life.look).Magnitude <= Tune.LifeReactRange;
    end;

    return v522;
end;

local function lifeReacts(p523, p524) -- Line: 1822
    -- upvalues: u101 (ref), u67 (ref), CrowdThings (copy), Tune (copy)
    local mind = p523.mind;
    mind.seenEvent = p524.id;
    mind.topic = p524.topic or mind.topic;
    u101 = u101 * 16807 % 2147483647;
    mind.sayIn = math.min(mind.sayIn, (u101 - 1) / 2147483646 + 0.6);
    p523.life.reactAt = u67;
    local thing = p524.thing;
    p523.subject = p524.subject;
    p523.subjectAt = u67;
    p523.eventThing = thing;
    CrowdThings.remember(p523, p524);

    if CrowdThings.fearLearn(p523, p524) then
        u101 = u101 * 16807 % 2147483647;
        local math_min_ret = math.min(mind.sayIn, (u101 - 1) / 2147483646 + 0.8);
        mind.topic = "Feared";
        mind.sayIn = math_min_ret;
        local life = p523.life;

        if not life then
            return;
        end;

        if life.spot and life.spot.taken == p523 then
            life.spot.taken = nil;
        end;

        p523.life = nil;
        u101 = u101 * 16807 % 2147483647;
        p523.lifeNext = u67 + Tune.LifeGapMin + (Tune.LifeGapMax - Tune.LifeGapMin) * ((u101 - 1) / 2147483646);
    end;
end;

function u2.aboutPain(p525) -- Line: 1842
    local kind = p525.kind;
    local v526;

    if kind == "Hit" or (kind == "Body" or (kind == "Blast" or kind == "Shot" and (p525.agent == nil and p525.by ~= "Dummy"))) then
        v526 = true;
    elseif kind == "Toy" then
        v526 = p525.agent ~= nil and true or p525.subject ~= nil;
    else
        v526 = false;
    end;

    return v526;
end;

local function seesEvent(p527, p528) -- Line: 1853
    -- upvalues: u79 (ref), Tune (copy), Tune2 (copy), CrowdThings (copy), Seen (copy)
    local kind = p528.kind;

    if p528.agent == p527 or p528.subject == p527 or (kind == "Toy" or kind == "Sight") and p527.mind.grounded then
        return nil;
    end;

    if not u79 then
        local kind2 = p528.kind;
        local v529;

        if kind2 == "Hit" or (kind2 == "Body" or (kind2 == "Blast" or kind2 == "Shot" and (p528.agent == nil and p528.by ~= "Dummy"))) then
            v529 = true;
        elseif kind2 == "Toy" then
            v529 = p528.agent ~= nil and true or p528.subject ~= nil;
        else
            v529 = false;
        end;

        if v529 then
            return nil;
        end;
    end;

    if p528.spell and p527.spellSeen == p528.spell then
        return nil;
    end;

    local life = p527.life;
    local v530;

    if life == nil or p528.kind ~= "Toy" and p528.kind ~= "Sight" or (life.thing == nil or p528.thing ~= life.thing) then
        v530 = false;
    else
        v530 = (p528.pos - life.look).Magnitude <= Tune.LifeReactRange;
    end;

    if v530 then
        return "Life";
    end;

    local v531 = p528.pos.X - p527.pos.X;
    local v532 = p528.pos.Z - p527.pos.Z;

    if v531 * v531 + v532 * v532 > Tune2.SeeRadius * Tune2.SeeRadius then
        return nil;
    end;

    if kind == "Sight" then
        return CrowdThings.faces(p527, p528.pos, Seen.Tune.FaceCos) and "See" or nil;
    end;

    if kind ~= "Car" then
        return "See";
    end;

    local v533;

    if Seen.light(p528.half) then
        v533 = Seen.Tune.LightFast;
    else
        v533 = Seen.Tune.CarFast;
    end;

    return v533 <= p528.speed and not CrowdThings.carStep(p527, p528) and "See" or nil;
end;

local function playerInRing(p534, p535) -- Line: 1879
    -- upvalues: u72 (ref), Tune (copy)
    local pos = (p535 or u72).pos;

    if not pos then
        return false;
    end;

    local center = p534.center;
    local v536;

    if math.abs(pos.X - center.X) <= p534.half and math.abs(pos.Z - center.Z) <= p534.half then
        v536 = math.abs(pos.Y - center.Y) <= Tune.RingPlayerHeight;
    else
        v536 = false;
    end;

    return v536;
end;

local function ringPlayer(p537) -- Line: 1890
    -- upvalues: u73 (ref), u1 (copy)
    local onPlayer = p537.onPlayer;

    if onPlayer == true then
        return u73;
    end;

    if onPlayer then
        return u1.rowOf[onPlayer];
    end;

    return nil;
end;

function u1.ringJoiner(p538) -- Line: 1897
    -- upvalues: u73 (ref), playerInRing (copy), u1 (copy)
    if u73.pos and (not u73.down and playerInRing(p538, u73)) then
        return true;
    end;

    for i, v in u1.rowOf do
        if v.pos and (not v.down and playerInRing(p538, v)) then
            return i;
        end;
    end;

    return nil;
end;

local CrowdRing = require(script.Parent.CrowdRing);

function u1.ringThird(p539: any, p540: vector) -- Line: 1913
    -- upvalues: u73 (ref), playerInRing (copy), u1 (copy)
    local v541, v542;

    if u73.pos and playerInRing(p539, u73) then
        v541 = u73.pos;
        v542 = (u73.pos - p540).Magnitude;
    else
        v542 = (1 / 0);
        v541 = nil;
    end;

    for _, v in u1.rowOf do
        if v.pos and (playerInRing(p539, v) and (v.pos - p540).Magnitude < v542) then
            v541 = v.pos;
            v542 = (v.pos - p540).Magnitude;
        end;
    end;

    return v541;
end;

local function fillRing(p543, p544) -- Line: 1926
    -- upvalues: CrowdRing (copy), u1 (copy), u73 (ref), playerInRing (copy)
    local ringWon = p543.ringWon;
    p544.ringCorner = nil;
    p544.ringFoe = nil;
    p544.ringFoeSwing = false;
    p544.ringWon = ringWon;
    p544.ringLeave = nil;
    p544.ringThird = nil;
    p544.ringFoeDown = nil;
    p544.ringWatch = nil;
    p544.ringSpot = nil;
    p544.ringCheer = false;
    local ringFight = p543.ringFight;

    if p543.ringLeave and (not ringFight or ringFight.phase == "Over") then
        CrowdRing.fillLeave(p543, p544);
    end;

    if ringFight then
        local ring = ringFight.ring;
        local half = ring.half;
        p544.ringCenter = ring.center;
        p544.ringHalf = half;
        local v545;

        if ringFight.a == p543 then
            v545 = ringFight.b;
        else
            v545 = ringFight.a;
        end;

        if ringFight.phase == "WalkIn" then
            local pos = v545.pos;
            p544.ringCorner = p543.ringCorner;
            p544.ringFoe = pos;
            p544.ringThird = u1.ringThird(ring, p543.pos);

            return;
        end;

        if ringFight.phase == "Fight" then
            local onPlayer = ringFight.onPlayer;
            local v546;

            if onPlayer == true then
                v546 = u73;
            elseif onPlayer then
                v546 = u1.rowOf[onPlayer];
            else
                v546 = nil;
            end;

            if ringFight.onPlayer and not (v546 and playerInRing(ring, v546)) then
                ringFight.onPlayer = nil;
                v546 = nil;
            end;

            if v546 and CrowdRing.onHim(p543, v546) then
                local pos = v545.pos;
                p544.ringFoe = v546.pos;
                p544.ringThird = pos;

                return;
            end;

            if ringFight.armed and not v545.mind.grounded then
                p544.ringThird = u1.ringThird(ring, p543.pos);
                p543.mind.shootRest = 0;

                return;
            end;

            p544.ringFoe = v545.pos;
            local v547;

            if v545.mind.swingLeft > 0 then
                v547 = v545.mind.swingIn > 0;
            else
                v547 = false;
            end;

            p544.ringFoeSwing = v547;
            p544.ringFoeDown = v545.mind.grounded == true;
            p544.ringThird = u1.ringThird(ring, p543.pos);
        end;
    elseif p543.ringWatch then
        local ringSpot = p543.ringSpot;
        p544.ringWatch = p543.ringWatch.ring.center;
        p544.ringSpot = ringSpot;
        p544.ringCheer = p543.ringWatch.cheer > 0;
    end;
end;

local function graveWay(p548, p549) -- Line: 1968
    -- upvalues: u89 (ref), Tune2 (copy)
    local v550 = u89 and u89.route;

    if not v550 or (v550.field or p549.field) then
        return nil;
    end;

    local pos = p548.pos;
    local bed = v550.bed;

    if pos.X >= bed.x0 and (pos.X <= bed.x1 and (pos.Z >= bed.z0 and pos.Z <= bed.z1)) then
        return nil;
    end;

    if not p549.atGate and (pos - v550.outside).Magnitude <= Tune2.ArriveDistance then
        p549.atGate = true;
    end;

    if p549.atGate then
        return v550.inside;
    end;

    return v550.outside;
end;

local function turnUid() -- Line: 1988
    -- upvalues: u72 (ref)
    local who = u72.who;

    return who and who.userId or nil;
end;

local function turnOn(p551: any, p552: number?) -- Line: 1993
    p551.turnUid = p552;
    local dummy = p551.dummy;

    if dummy and dummy.onPlayer ~= p552 then
        dummy.onPlayer = p552;
    end;
end;

u1.onAt = (-1 / 0);
u1.onCount = {};
u1.onLower = {};
u1.downOf = {};
u1.rowOf = {};

local function othersOn(p553: number?) -- Line: 2006
    -- upvalues: Who (copy), u67 (ref), u1 (copy), Tune (copy), u2 (copy)
    if p553 == nil or Who.count() < 2 then
        return 0, 0;
    end;

    if u67 - u1.onAt >= Tune.OthersOnEvery or u67 < u1.onAt then
        u1.onAt = u67;
        table.clear(u1.onCount);
        table.clear(u1.onLower);
        local v554 = Who.me();

        if v554 then
            v554 = v554.userId;
        end;

        for _, v in u2.hooks.bodies() do
            local v555 = v.puppet and v.onPlayer;

            if v555 then
                u1.onCount[v555] = (u1.onCount[v555] or 0) + 1;
                local v556 = u2.hooks.refereeOf(v);

                if v554 and (v556 and v556 < v554) then
                    u1.onLower[v555] = (u1.onLower[v555] or 0) + 1;
                end;
            end;
        end;
    end;

    return u1.onCount[p553] or 0, u1.onLower[p553] or 0;
end;

local function turnsTaken(p557: any, p558: number?) -- Line: 2031
    -- upvalues: u80 (copy), u67 (ref), Tune (copy)
    local v559 = 0;

    for i, v in u80 do
        if i.removed or u67 - v > Tune.TurnStale then
            u80[i] = nil;
            i.turnUid = nil;
            local dummy = i.dummy;

            if dummy and dummy.onPlayer ~= nil then
                dummy.onPlayer = nil;
            end;
        elseif i ~= p557 and (p558 == nil or (i.turnUid == nil or i.turnUid == p558)) then
            v559 = v559 + 1;
        end;
    end;

    return v559;
end;

local function canTake(p560) -- Line: 2050
    -- upvalues: u67 (ref), u72 (ref), u1 (copy), Arsenal (copy), Tune (copy), othersOn (copy), u80 (copy), turnsTaken (copy), u81 (copy)
    if p560.mind.buddy or u67 < (p560.noTurnUntil or (-1 / 0)) then
        return false;
    end;

    local who = u72.who;
    local v561 = who and who.userId or nil;
    local v562;

    if u1.fightBack.on then
        v562 = Arsenal.Tune.PlayerCapFightBack;
    else
        v562 = Tune.PlayerCap;
    end;

    local v563, v564 = othersOn(v561);

    if u80[p560] ~= nil and (v561 == nil or p560.turnUid == v561) then
        return v564 == 0 and true or turnsTaken(nil, v561) <= v562 - v564;
    end;

    local v565;

    if (u81[p560] or 0) <= u67 then
        v565 = turnsTaken(p560, v561) + v563 < v562;
    else
        v565 = false;
    end;

    return v565;
end;

local function takeTurn(p566) -- Line: 2065
    -- upvalues: canTake (copy), u80 (copy), u67 (ref), u72 (ref), u73 (ref), u2 (copy)
    if not canTake(p566) then
        if u80[p566] then
            u80[p566] = nil;
            p566.turnUid = nil;
            local dummy = p566.dummy;

            if dummy and dummy.onPlayer ~= nil then
                dummy.onPlayer = nil;
            end;
        end;

        return false;
    end;

    local v567 = u80[p566] == nil;
    u80[p566] = u67;
    local who = u72.who;
    local v568 = who and who.userId or nil;
    p566.turnUid = v568;
    local dummy = p566.dummy;

    if dummy and dummy.onPlayer ~= v568 then
        dummy.onPlayer = v568;
    end;

    if v567 and u72 == u73 then
        u2.hooks.onHim(p566);
    end;

    return true;
end;

u3.ZOMBIE_HUNT = {
    Zombie = true,
    ZombiePounce = true,
    ZombieCrawl = true,
    Worm = true
};
local fillSense = require(script.Parent.CrowdSense).bind({
    Crowd = u2,
    U2 = u1,
    T = Tune,
    B = Tune2,
    K = u3,
    Things = CrowdThings,
    agents = u61,
    events = u65,
    BrainLogic = BrainLogic,
    WalkLogic = WalkLogic,
    Arsenal = Arsenal,
    FirstAidMath = FirstAidMath,
    Seen = Seen,
    Memory = Memory,
    Traits = Traits,
    Fear = Fear,
    SizeFight = SizeFight,
    Treat = Treat,

    state = function() -- Line: 2091, Name: state
        -- upvalues: u67 (ref), u72 (ref), u85 (ref), u79 (ref), u77 (ref), u76 (ref), u74 (ref), u88 (ref), u82 (ref)
        return u67, u72, u85, u79, u77, u76, u74, u88, u82;
    end,

    canTake = canTake,
    carryFits = carryFits,
    dice = dice,
    fillRing = fillRing,
    freeSeat = freeSeat,
    graveWay = graveWay,
    isBurning = isBurning,
    isZombie = isZombie,
    kindOf = kindOf,
    leaveSeat = leaveSeat,
    lifeReacts = lifeReacts,
    nearest = nearest,
    reactDelay = reactDelay,
    rushOn = rushOn,
    safePlace = safePlace,
    seesEvent = seesEvent,
    threat = threat,
    threatsOn = threatsOn,
    upright = upright,
    wake = wake,
    walking = walking
}).fillSense;

local function backAgain(p569, p570) -- Line: 2103
    -- upvalues: u2 (copy), BrainLogic (copy), u67 (ref), wake (copy), u61 (copy), endTask (copy), trySay (copy)
    u2.hooks.revived(p569, p570);
    BrainLogic.revived(p569.mind);
    p569.laidBy = p570;
    p569.revivedAt = u67;
    wake(p569, 0);

    for _, v in u61 do
        local task = v.task;

        if task and (task.kind == "Mourn" and task.target == p569) then
            endTask(v);
            trySay(v, "Relief", "RevivedSeen", p569.name);
        end;
    end;
end;

local u636 = {
    Shoot = function(p571, p572) -- Line: 2118, Name: Shoot
        -- upvalues: u80 (copy)
        if p571.shootsPlayer and not u80[p571] then
            return;
        end;

        p571:fire(p572.shootAt, p572.shootHand);
    end,

    Swing = function(p573, p574) -- Line: 2125, Name: Swing
        -- upvalues: u1 (copy), u67 (ref), u80 (copy)
        if not p573.swing then
            return;
        end;

        local foe = p573.foe;

        if not foe or foe.removed then
            if p573.shootsPlayer and u80[p573] then
                p573:swing(nil, p574.overlay);
            end;

            return;
        end;

        if not (p573.ringFight or u1.FoeView.fair(foe)) then
            return;
        end;

        p573:swing(foe, p574.overlay);
        foe.hurtBy = p573;
        foe.hurtByAt = u67;
        u1.grudge(foe, p573);
    end,

    Reload = function(p575) -- Line: 2141, Name: Reload
        if p575.reload then
            p575:reload();
        end;
    end,

    Rearm = function(p576) -- Line: 2147, Name: Rearm
        if p576.rearm then
            p576:rearm();
        end;
    end,

    TakeSeat = function(p577) -- Line: 2152, Name: TakeSeat
        if p577.seat and not p577.seated then
            p577.seated = p577:takeSeat(p577.seat);
        end;
    end,

    SizeMove = function(p578, p579) -- Line: 2158, Name: SizeMove
        -- upvalues: u2 (copy), u80 (copy), u72 (ref)
        local v580;

        if p578.mind.state == "Fight" then
            v580 = u80[p578] ~= nil;
        else
            v580 = false;
        end;

        u2.hooks.sizeMove(p578, p579, v580, u2.hurtsPlayer, u72.who);
    end,

    Punch = function(p581, p582) -- Line: 2161, Name: Punch
        -- upvalues: u72 (ref), Tune (copy), u80 (copy), u2 (copy)
        if u72.pos and ((u72.pos - p581.pos).Magnitude <= Tune.PunchReach and u80[p581]) then
            u2.hooks.punchPlayer(p581, p581.mind.brute and "Brute" or "Jab", p582.overlay, u72.who);
        end;
    end,

    RingPunch = function(u583, p584) -- Line: 2168, Name: RingPunch
        -- upvalues: u2 (copy), Tune2 (copy), u73 (ref), u1 (copy), playerInRing (copy), CrowdRing (copy), u101 (ref)
        local u585 = p584.ringPower or 0;
        local u586 = p584.ringHead or 0;
        u2.hooks.atHit(u583, p584.overlay, function() -- Line: 2170
            -- upvalues: u583 (copy), Tune2 (ref), u73 (ref), u1 (ref), playerInRing (ref), CrowdRing (ref), u2 (ref), u585 (copy), u101 (ref), u586 (copy)
            local ringFight = u583.ringFight;

            if u583.removed or (not ringFight or ringFight.phase ~= "Fight") then
                return;
            end;

            local v587 = Tune2.RingReach + 1;
            local onPlayer = ringFight.onPlayer;
            local v588;

            if onPlayer == true then
                v588 = u73;
            elseif onPlayer then
                v588 = u1.rowOf[onPlayer];
            else
                v588 = nil;
            end;

            if v588 and (playerInRing(ringFight.ring, v588) and CrowdRing.onHim(u583, v588)) then
                if v588.pos and (v588.pos - u583.pos).Magnitude <= v587 then
                    u2.hooks.punchPlayer(u583, u585 >= Tune2.RingStaggerAt and "Hook" or "Jab", nil, v588.who);
                end;

                return;
            end;

            local v589;

            if ringFight.a == u583 then
                v589 = ringFight.b;
            else
                v589 = ringFight.a;
            end;

            if v589.removed or (v587 < (v589.pos - u583.pos).Magnitude or v589.mind.dodgeLeft > 0) then
                return;
            end;

            local v590 = u1.FoeView.of(v589);
            v590.ring = false;

            if not u1.FairFight.ok(v590) then
                return;
            end;

            local mind = v589.mind;
            local v591 = u585;
            local v592;

            if mind.guardLeft > 0 then
                u101 = u101 * 16807 % 2147483647;
                v592 = (u101 - 1) / 2147483646 < 0.5 and "LeftLowerArm" or "RightLowerArm";
                v591 = v591 * Tune2.RingGuardTakes;
            else
                u101 = u101 * 16807 % 2147483647;
                local v593 = (u101 - 1) / 2147483646;

                if v593 < u586 then
                    v592 = "Head";
                elseif v593 < u586 + 0.3 then
                    v592 = "UpperTorso";
                else
                    v592 = "LowerTorso";
                end;
            end;

            v589:takePunch(v592, v591, u583.pos, u583.dummy);

            if v592 == "Head" and Tune2.RingStaggerAt <= v591 then
                mind.staggerLeft = Tune2.RingStagger;
            end;

            if Tune2.RingStaggerAt <= v591 then
                ringFight.cheer = 1.5;
            end;
        end);
    end,

    Bandage = function(p594) -- Line: 2212, Name: Bandage
        local task = p594.task;

        if task and not task.target.removed then
            task.target:takeBandage(p594);
            task.target.mind.helped = true;
            task.wrapped = true;
        end;
    end,

    SelfBandage = function(p595) -- Line: 2220, Name: SelfBandage
        p595:takeBandage();
    end,

    Cpr = function(p596) -- Line: 2225, Name: Cpr
        -- upvalues: u67 (ref), Tune (copy), u2 (copy)
        local task = p596.task;

        if task and (task.kind == "Revive" and not task.target.removed) then
            local v597 = not task.cprAt and 0 or u67 - task.cprAt;
            task.cprAt = u67;

            if v597 > 0 and v597 <= Tune.MaxDt then
                u2.hooks.care(task.target, "CprTick", {
                    gap = v597,
                    attacker = p596.dummy
                });
            end;
        end;
    end,

    CprCheck = function(p598) -- Line: 2235, Name: CprCheck
        -- upvalues: u67 (ref)
        local task = p598.task;

        if task and (task.kind == "Revive" and task.cprAt) then
            task.cprAt = u67;
        end;
    end,

    Revived = function(p599) -- Line: 2243, Name: Revived
        -- upvalues: u2 (copy), backAgain (copy)
        local task = p599.task;

        if task then
            if task.kind == "Revive" then
                task = task.target;
            else
                task = false;
            end;
        end;

        if not (task and (not task.removed and u2.hooks.care(task, "CprRevive", {
            attacker = p599.dummy
        }))) then
            return;
        end;

        backAgain(task, p599);
    end,

    CallKit = function(p600) -- Line: 2253, Name: CallKit
        -- upvalues: sendAider (copy)
        local task = p600.task;

        if task and (task.kind == "Revive" and not task.target.removed) then
            task.target.kitCall = true;
            sendAider(task.target);
        end;
    end,

    Clear = function(p601) -- Line: 2261, Name: Clear
        -- upvalues: u67 (ref)
        local task = p601.task;

        if task and (task.kind == "Revive" and not task.target.removed) then
            task.target.clearAt = u67;
        end;
    end,

    Shock = function(u602, p603) -- Line: 2269, Name: Shock
        -- upvalues: u2 (copy), u67 (ref), backAgain (copy)
        local task = u602.task;
        local u604;

        if task then
            if task.kind == "Revive" or task.kind == "Defib" then
                u604 = task.target;
            else
                u604 = false;
            end;
        else
            u604 = task;
        end;

        if not u604 or u604.removed then
            return;
        end;

        local u605 = p603.shockOk == true;
        u2.hooks.charge(u602);
        u2.hooks.atHit(u602, "KneelPaddles", function() -- Line: 2277
            -- upvalues: u602 (copy), u604 (copy), task (copy), u67 (ref), u605 (copy), u2 (ref), backAgain (ref)
            if u602.removed or (u604.removed or u602.task ~= task) then
                return;
            end;

            u604.shocks = (u604.shocks or 0) + 1;
            u604.shockAt = u67;
            local v606 = u605 and u2.hooks.care(u604, "Defib", {
                attacker = u602.dummy
            });
            u2.hooks.jolt(u604, u602);

            if v606 then
                backAgain(u604, u602);
            end;
        end);
    end,

    KitTreat = function(p607, p608) -- Line: 2291, Name: KitTreat
        -- upvalues: u2 (copy)
        local task = p607.task;
        local v609;

        if task then
            v609 = task.target;
        else
            v609 = task;
        end;

        if not (v609 and (not v609.removed and p608.treat)) then
            return;
        end;

        u2.hooks.treat(v609, p608.treat, p608.treatPart, p607);

        if task.kind ~= "Help" then
            if p608.treat == "Adrenaline" then
                v609.dosed = true;
            end;

            return;
        end;

        task.treats = (task.treats or 0) + 1;
        v609.mind.helped = true;
        task.wrapped = task.wrapped or p608.treat == "Bandage";
    end,

    BrawlPunch = function(u610, p611) -- Line: 2307, Name: BrawlPunch
        -- upvalues: u2 (copy), Tune (copy), u1 (copy), u3 (copy), u101 (ref), u67 (ref)
        u2.hooks.atHit(u610, p611.overlay, function() -- Line: 2308
            -- upvalues: u610 (copy), Tune (ref), u1 (ref), u3 (ref), u101 (ref), u67 (ref)
            local foe = u610.foe;

            if not (u610.removed or (not foe or (foe.removed or ((foe.pos - u610.pos).Magnitude > Tune.PunchReach or not u1.FoeView.fair(foe))))) then
                u101 = u101 * 16807 % 2147483647;
                foe:takePunch(u3.BRAWL_BITE_PARTS[math.floor((u101 - 1) / 2147483646 * #u3.BRAWL_BITE_PARTS) + 1], Tune.BrawlPower, u610.pos, u610.dummy);
                foe.hurtBy = u610;
                foe.hurtByAt = u67;
                u1.grudge(foe, u610);
            end;
        end);
    end,

    Bite = function(u612, p613) -- Line: 2320, Name: Bite
        -- upvalues: u72 (ref), Tune (copy), u80 (copy), u2 (copy), nearest (copy), u1 (copy), u3 (copy), u101 (ref)
        if u612.preyPlayer then
            if u72.pos and ((u72.pos - u612.pos).Magnitude <= Tune.BiteReach and u80[u612]) then
                u2.hooks.punchPlayer(u612, "Bite", p613.overlay, u72.who);
            end;

            return;
        end;

        u2.hooks.atHit(u612, p613.overlay, function() -- Line: 2327
            -- upvalues: u612 (copy), nearest (ref), Tune (ref), u1 (ref), u3 (ref), u101 (ref), u2 (ref)
            local v614;

            if u612.removed then
                v614 = nil;
            else
                v614 = nearest(u612, Tune.BiteReach, u1.biteable);
            end;

            if v614 then
                u101 = u101 * 16807 % 2147483647;
                local v615 = u3.BRAWL_BITE_PARTS[math.floor((u101 - 1) / 2147483646 * #u3.BRAWL_BITE_PARTS) + 1];
                u2.hooks.contact(v614, v615, {
                    kind = "Pierce",
                    penetration = 1,
                    infect = true,
                    power = Tune.BitePower,
                    attacker = u612.dummy
                }, u612.pos);
            end;
        end);
    end,

    PounceLeap = function(p616, p617) -- Line: 2335, Name: PounceLeap
        if p616.leap then
            p616:leap(p617.leapTo, p617.leapSpeed, p617.leapUp);
        end;
    end,

    PounceHit = function(p618) -- Line: 2341, Name: PounceHit
        -- upvalues: u72 (ref), Tune (copy), u80 (copy), u2 (copy), nearest (copy), onItsFeet (copy)
        if p618.preyPlayer then
            if u72.pos and ((u72.pos - p618.pos).Magnitude <= Tune.PounceReach and u80[p618]) then
                u2.hooks.punchPlayer(p618, "Pounce", nil, u72.who);
            end;

            return;
        end;

        local v619 = nearest(p618, Tune.PounceReach, onItsFeet);

        if v619 then
            u2.hooks.contact(v619, "UpperTorso", {
                kind = "Blunt",
                power = Tune.PouncePower,
                attacker = p618.dummy
            }, p618.pos);

            if v619.takePounce then
                v619:takePounce(p618.pos);

                return;
            end;

            v619.body:knockOver(2);
        end;
    end,

    StrayFalls = function(p620) -- Line: 2359, Name: StrayFalls
        -- upvalues: u2 (copy), DummyLines (copy)
        local task = p620.task;
        u2.reportEvent("Toy", p620.pos, task and task.zone == "Water" and "Water" or (task and task.zone == "Lava" and "Lava" or DummyLines.KindTopics.Falls), p620);
    end,

    Press = function(p621) -- Line: 2364, Name: Press
        -- upvalues: Tune (copy)
        local task = p621.task;

        if task and not task.pressed then
            task.pressed = true;
            task.target.unghostBy = nil;
            task.target:setGhost(true);
            local vitals = task.target.body.vitals;
            vitals.bleed = vitals.bleed * Tune.PressBleed;
        end;
    end,

    Drag = function(p622) -- Line: 2374, Name: Drag
        local task = p622.task;

        if task and not task.dragging then
            task.dragging = true;
            task.target.unghostBy = nil;
            task.target:setGhost(true);
            p622:startDrag(task.target);
            task.target.draggedBy = p622;
        end;
    end,

    Lift = function(p623) -- Line: 2386, Name: Lift
        -- upvalues: wake (copy)
        local task = p623.task;

        if task and (not task.carrying and p623.startCarry) then
            task.carrying = true;
            task.target.unghostBy = nil;
            task.target:setGhost(true);
            local carryStyle = p623.mind.carryStyle;
            local v624;

            if carryStyle == "Pair" then
                v624 = task.pair;
            else
                v624 = nil;
            end;

            p623:startCarry(task.target, carryStyle, v624);

            if carryStyle == "Pair" and task.pair then
                wake(task.pair, 0);
            end;
        end;
    end,

    PairReady = function(p625) -- Line: 2400, Name: PairReady
        local task = p625.task;

        if task and task.kind == "PairHelp" then
            task.ready = true;
        end;
    end,

    SupportOn = function(p626) -- Line: 2407, Name: SupportOn
        -- upvalues: wake (copy)
        local task = p626.task;

        if task and (task.kind == "Help" and not (task.supportOn or task.target.removed)) then
            task.supportOn = true;
            task.target.supportedBy = p626;
            task.target.unghostBy = nil;
            task.target:setGhost(true);
            wake(task.target, 0);
        end;
    end,

    SupportOff = function(p627) -- Line: 2417, Name: SupportOff
        -- upvalues: u67 (ref), wake (copy)
        local task = p627.task;

        if task and (task.supportOn and task.target.supportedBy == p627) then
            task.supportOn = false;
            task.target.supportedBy = nil;
            local target = task.target;
            task.target.unghostBy = p627;
            target.unghostAt = u67;
            wake(task.target, 0);
        end;
    end,

    HandUpAt = function(p628) -- Line: 2427, Name: HandUpAt
        -- upvalues: u67 (ref), wake (copy)
        local task = p628.task;

        if task and (task.kind == "HandUp" and not task.at) then
            task.at = u67;
            wake(task.target, 0);
        end;
    end,

    Buried = function(p629) -- Line: 2434, Name: Buried
        -- upvalues: u78 (ref), endTask (copy), Tune (copy), u61 (copy), u1 (copy), Chains (copy), cancelChat (copy), u2 (copy), CrowdThings (copy)
        local task = p629.task;

        if task and (task.kind == "Bury" and not u78) then
            endTask(p629);

            return;
        end;

        if task and task.kind == "Bury" then
            local target = task.target;
            local name = target.name;
            local gravePos = task.gravePos;
            local field = task.field;

            if field then
                local v630 = target.pos - p629.pos;
                local Vector3_new_ret = Vector3.new(v630.X, 0, v630.Z);
                gravePos = target.pos + (Vector3_new_ret.Magnitude <= 0.1 and Vector3.new(1, 0, 0) or Vector3_new_ret.Unit) * Tune.FieldGraveOff;
            end;

            endTask(p629);
            local v631 = {};

            for _, v in u61 do
                local v632;

                if v.task == nil or v.task.kind ~= "Mourn" then
                    v632 = false;
                else
                    v632 = v.task.target == target;
                end;

                if #v631 < Tune.GraveMourners and (v ~= p629 and (v.griefFor == target and (v632 or u1.freeOf(v, true)))) and (v.pos - gravePos).Magnitude <= Chains.Tune.VisitReach then
                    if v632 then
                        endTask(v);
                    elseif v.chat then
                        cancelChat(v);
                    end;

                    table.insert(v631, v);
                end;

                if v.griefFor == target then
                    v.griefFor = nil;
                end;
            end;

            u2.hooks.removeCorpse(target);
            u2.hooks.grave(name, gravePos, field, target.dummy);
            CrowdThings.buried(p629, name, gravePos, field, v631);
        end;
    end,

    CheckCall = function(p633) -- Line: 2471, Name: CheckCall
        -- upvalues: u67 (ref), u69 (ref)
        local task = p633.task;

        if task and (task.kind == "Help" or task.kind == "Revive") then
            task.checked = true;

            if task.kind == "Revive" and task.cprAt then
                task.cprAt = u67;
            end;

            u69 = 0;
        end;
    end,

    MedicGiveUp = function(p634) -- Line: 2482, Name: MedicGiveUp
        -- upvalues: u67 (ref), MedicSeek (copy)
        local v635 = u67 + MedicSeek.Tune.Rest;
        p634.seekMedic = nil;
        p634.medicRest = v635;
    end
};

local function onDeath(p637) -- Line: 2487
    -- upvalues: u1 (copy), u79 (ref), sendReviver (copy), Tune (copy), nearest (copy), freeMourner (copy), giveTask (copy), wake (copy), u61 (copy), Chains (copy)
    u1.report("Body", p637.pos, nil, p637, nil, p637.lastBy, nil, nil, nil, nil, p637.lastUid);

    if not u79 then
        return;
    end;

    sendReviver(p637);
    local v638 = 0;

    while true do
        local v639 = v638 < Tune.MaxMourners and nearest(p637, Tune.MourRadius, freeMourner);

        if not v639 then
            break;
        end;

        giveTask(v639, {
            kind = "Mourn",
            target = p637
        });
        v638 = v638 + 1;
        wake(v639, Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (v639.id * 0.6180339887 % 1));
    end;

    for _, v in u61 do
        if v ~= p637 and (v.task and (v.task.kind == "Mourn" and v.task.target == p637) or Chains.knew(v.mind, p637.name) and (v.pos - p637.pos).Magnitude <= Tune.MourRadius) then
            u1.grieve(v, p637);
        end;
    end;
end;

local function afterThink(p640, p641) -- Line: 2513
    -- upvalues: u1 (copy), trySay (copy), freeSeat (copy), u83 (ref), u3 (copy), takeTurn (copy), u80 (copy), u636 (copy), u2 (copy), leaveTask (copy), cancelChat (copy), endTask (copy), onDeath (copy), u79 (ref), u67 (ref), wantsHelper (copy), wantsReviver (copy), BrainLogic (copy), u69 (ref)
    if p641.mood then
        local v642, v643 = u1.toHim(p640, p641.topic);

        if not (v642 and trySay(p640, p641.mood, v642, p641.sayName, v643)) then
            trySay(p640, p641.mood, p641.topic, p641.sayName);
        end;
    end;

    if p641.state == "Sit" then
        local v644 = not p640.seat and freeSeat(p640);

        if v644 then
            v644.user = p640;
            p640.seat = v644;
        end;
    elseif p640.seat then
        local mind = p640.mind;

        if p640.seated and (((mind.panicLeft > 0 or (mind.afterLook == "Panic" or p641.state == "HandsUp")) and true or p641.state == "BackOff") and u83) then
            u83(p640.dummy);
        end;

        local seat = p640.seat;

        if seat then
            seat.user = nil;
            p640.seat = nil;

            if p640.seated then
                p640.seated = false;
                p640:leaveSeat();
            end;
        end;
    end;

    local state = p641.state;

    if state == "Fight" or p640.shootsPlayer and p641.gunClip ~= nil or p640.preyPlayer and u3.ZOMBIE_HUNT[state] then
        takeTurn(p640);
    elseif u80[p640] or p640.turnUid then
        u80[p640] = nil;
        p640.turnUid = nil;
        local dummy = p640.dummy;

        if dummy and dummy.onPlayer ~= nil then
            dummy.onPlayer = nil;
        end;
    end;

    local action = p641.action;
    local v645 = action and u636[action];

    if v645 then
        v645(p640, p641);
    end;

    if p640.mind.sizeK then
        u2.hooks.sizeThink(p640);
    end;

    if p640.task and (p640.mind.taskDone or p640.task.kind == "Stray" and (p641.state ~= "Stray" and p641.state ~= "OhNo")) then
        leaveTask(p640);
    end;

    local v646 = (p641.state == "Dead" or p641.state == "StandDead") and true or not p640.body.vitals.alive;

    if v646 and not p640.wasDead then
        p640.wasDead = true;
        cancelChat(p640);
        endTask(p640);
        onDeath(p640);
    elseif not v646 then
        if p640.wasDead and (u79 and (not p640.revivedAt or u67 - p640.revivedAt >= 1)) and not p640.body.vitals.zombie then
            u1.report("Sight", p640.pos, "RevivedSeen", p640, nil, "Player", nil);
        end;

        if p640.wasDead then
            u1.grieve(nil, p640);
        end;

        p640.wasDead = false;
    end;

    local v647 = not p640.helper and wantsHelper(p640) or (not p640.reviver and p640.body.vitals.heartStopped and true or false) and wantsReviver(p640) or not p640.foe and BrainLogic.wantsBrawl(p640.mind);

    if v647 and not p640.calling then
        u69 = 0;
    end;

    p640.calling = v647;
end;

u3.CALM_STILL = {
    Idle = true,
    Chat = true,
    Sit = true,
    Life = true,
    RingWatch = true
};

local function thinkGap(p648) -- Line: 2589
    -- upvalues: u3 (copy), Tune (copy), u67 (ref), u2 (copy), u72 (ref)
    if p648.wasDead and (p648.mind.state == "Dead" and not u3.Vitals.inReviveWindow(p648.body.vitals)) then
        return Tune.MaxDt - 0.1;
    end;

    if p648.alertUntil and u67 < p648.alertUntil then
        return Tune.ThinkNear;
    end;

    if p648.rig and p648.rig.frozen or u2.hooks.asleep(p648) then
        return Tune.MaxDt - 0.1;
    end;

    local pos = u72.pos;

    if not pos then
        return Tune.ThinkMid;
    end;

    local v649 = p648.pos.X - pos.X;
    local v650 = p648.pos.Z - pos.Z;
    local v651 = v649 * v649 + v650 * v650;

    if v651 > Tune.NearDistance * Tune.NearDistance then
        if v651 <= Tune.FarDistance * Tune.FarDistance then
            return Tune.ThinkMid;
        end;

        return Tune.ThinkFar;
    end;

    local mind = p648.mind;

    if u3.CALM_STILL[mind.state] and not (p648.walking or (p648.task or mind.grounded)) then
        return Tune.ThinkMid;
    end;

    return Tune.ThinkNear;
end;

u3.PLAYER_KEEP = 1.25;
u3.PLAYER_DWELL = 0.5;
u3.HIT_HOLD = 8;

function u1.here(p652, p653) -- Line: 2627
    -- upvalues: u73 (ref), u1 (copy)
    local v654;

    if p652 == u73 then
        v654 = true;
    elseif p653 == nil or p652.who ~= p653 then
        v654 = false;
    else
        v654 = u1.rowOf[p653.userId] == p652;
    end;

    return v654;
end;

function u1.hitHolds(p655, p656) -- Line: 2631
    -- upvalues: u67 (ref)
    local v657;

    if p656 == nil or u67 >= (p655.hitUntil or (-1 / 0)) then
        v657 = false;
    else
        v657 = not p656.down;

        if v657 then
            v657 = not (p656.who and p656.who.dead);
        end;
    end;

    return v657;
end;

function u1.thinkPlayer(p658) -- Line: 2634
    -- upvalues: u67 (ref), Tune (copy), u1 (copy), Who (copy), u73 (ref), u3 (copy)
    local threatBy = p658.threatBy;

    if threatBy and (threatBy.pos and (u67 - p658.threatAt <= Tune.ThreatMemory or u1.hitHolds(p658, threatBy))) and u1.here(threatBy, p658.threatWho) then
        return threatBy;
    end;

    local angerBy = p658.angerBy;

    if angerBy and (angerBy.pos and not (angerBy.down or angerBy.who and angerBy.who.dead)) and (u1.here(angerBy, p658.angerWho) and (p658.mind.shootLeft > 0 or (p658.mind.angryLeft > 0 or u67 - (p658.provokedAt or (-1 / 0)) <= Tune.ProvokedFor))) then
        return angerBy;
    end;

    local v659 = Who.crowdFor(p658.pos, u73);
    local crowdRow = p658.crowdRow;
    local v660;

    if crowdRow and (crowdRow ~= v659 and (crowdRow.pos and (v659.pos and not (crowdRow.down or crowdRow.who and crowdRow.who.dead)))) and u1.here(crowdRow, p658.crowdWho) then
        if (crowdRow.pos - p658.pos).Magnitude <= (v659.pos - p658.pos).Magnitude * u3.PLAYER_KEEP + 1 then
            p658.crowdOff = nil;
            v660 = false;
        else
            p658.crowdOff = p658.crowdOff or u67;
            v660 = u67 - p658.crowdOff >= u3.PLAYER_DWELL;
        end;
    else
        v660 = true;
    end;

    if not v660 then
        return crowdRow;
    end;

    local who = v659.who;
    p658.crowdRow = v659;
    p658.crowdWho = who;
    p658.crowdOff = nil;

    return v659;
end;

function u1.rowFor(p661) -- Line: 2664
    -- upvalues: Memory (copy), u73 (ref), u1 (copy)
    if p661 == true or type(p661) == "number" and p661 == Memory.me then
        return u73;
    end;

    if type(p661) == "number" then
        return u1.rowOf[p661];
    end;

    return nil;
end;

function u1.answer(p662, p663) -- Line: 2671
    -- upvalues: u67 (ref)
    if p663 then
        local who = p663.who;
        p662.angerBy = p663;
        p662.angerWho = who;
        p662.angerAt = u67;
    end;
end;

function u2.answerHim(p664) -- Line: 2678
    -- upvalues: u1 (copy), u73 (ref)
    u1.answer(p664, u73);
end;

local function runThink(p665) -- Line: 2683
    -- upvalues: u72 (ref), u1 (copy), u67 (ref), thinkGap (copy), fillSense (copy), u100 (copy), Tune (copy), afterThink (copy), u73 (ref)
    u72 = u1.thinkPlayer(p665);
    local v666 = u67 - p665.lastThink;
    p665.lastThink = u67;
    p665.nextThink = u67 + thinkGap(p665);
    p665.woken = false;
    fillSense(p665, u100);
    local v667 = p665:think(math.min(v666, Tune.MaxDt), u100);

    if v667 then
        afterThink(p665, v667);
    end;

    local vitals = p665.body.vitals;

    if vitals.infected and not (vitals.zombie or (vitals.noHead or vitals.brainHurt)) then
        local nextThink = p665.nextThink;
        local v668 = u67 + math.max(vitals.infectLeft, Tune.WakeMinGap);
        p665.nextThink = math.min(nextThink, v668);
    end;

    u72 = u73;
end;

function u1.safeThink(p669) -- Line: 2705
    -- upvalues: runThink (copy), u72 (ref), u73 (ref), u1 (copy)
    local success, result = pcall(runThink, p669);

    if not success then
        u72 = u73;
        u1.WarnOnce.error("CrowdThink", "[Dummies] A dummy\'s think failed (bug)\n" .. tostring(p669.name) .. ": " .. tostring(result));
    end;
end;

local CrowdChat = require(script.Parent.CrowdChat);

function u2.step(p670: number) -- Line: 2720
    -- upvalues: u92 (ref), u91 (ref), u67 (ref), u68 (ref), Tune (copy), rebuildHash (copy), u69 (ref), assign (copy), u97 (ref), assignLife (copy), CrowdChat (copy), u1 (copy), u84 (copy), CrowdRing (copy), u62 (copy), u61 (copy), u70 (ref), u71 (ref)
    if u92 then
        return;
    end;

    debug.profilebegin("Crowd.step");
    local v671 = p670 * u91;
    u67 = u67 + v671;
    u68 = u68 - p670;

    if u68 <= 0 then
        u68 = Tune.HashEvery;
        rebuildHash();
    end;

    u69 = u69 - v671;

    if u69 <= 0 then
        u69 = Tune.AssignEvery;
        assign();

        if u97 then
            assignLife();
        end;
    end;

    CrowdChat.tick(v671);
    local v672 = u1;
    v672.ringIn = v672.ringIn + v671;
    local v673, v674;

    if u1.ringIn >= Tune.RingEvery then
        for i = #u84, 1, -1 do
            CrowdRing.step(u84[i], u1.ringIn);
            local _ = i;
        end;

        u1.ringIn = 0;
        v673 = 1;
        v674 = 0;
    else
        v673 = 1;
        v674 = 0;
    end;

    while v673 <= #u62 do
        local v675 = u62[v673];

        if v675.removed or not v675.woken then
            table.remove(u62, v673);
        elseif u67 >= v675.nextThink and v674 < Tune.MaxWokenPerFrame then
            table.remove(u62, v673);
            u1.safeThink(v675);
            v674 = v674 + 1;
        else
            v673 = v673 + 1;
        end;
    end;

    local v676 = 0;

    for i = 1, #u61 do
        local v677 = #u61;

        if v677 == 0 then
            break;
        end;

        u70 = u70 % v677 + 1;
        local v678 = u61[u70];
        local v679;

        if u67 >= v678.nextThink then
            u1.safeThink(v678);
            v676 = v676 + 1;

            if Tune.MaxThinksPerFrame <= v676 then
                break;
            end;

            v679 = i;
        else
            v679 = i;
        end;
    end;

    u71 = v674 + v676;
    debug.profileend();
end;

local function applyKit(p680) -- Line: 2793
    -- upvalues: Arsenal (copy), u77 (ref), u1 (copy), BrainLogic (copy)
    if p680.roleWait then
        return;
    end;

    local v681 = Arsenal.role(p680.roleId);
    local v682 = u77;

    if v682 then
        if v681 == "Armed" then
            v682 = not p680.kitOff;
        else
            v682 = false;
        end;
    end;

    local v683 = u77 and v681 == "Brute";

    if v682 and not p680.kitDrawn then
        p680.kitDrawn = Arsenal.Kits[p680.kitKept or ""] or Arsenal.draw(u1.fightBack.dice:NextNumber(), u1.fightBack.dice:NextNumber());
    elseif not v682 then
        p680.kitDrawn = nil;
    end;

    local v684;

    if v682 then
        v684 = p680.kitDrawn;
    else
        v684 = nil;
    end;

    BrainLogic.setKit(p680.mind, v682, v683, v684);

    if p680.setKit then
        if v684 then
            v684 = v684.key;
        end;

        p680:setKit(v682, v683, v684);
    end;
end;

u2.roleKey = nil;

local function roleIn(p685: any, p686: number?) -- Line: 2817
    -- upvalues: u2 (copy), FirstAidMath (copy), Arsenal (copy), u61 (copy), BrainLogic (copy)
    p685.roleId = p686 or p685.id;

    if u2.roleKey then
        p685.firstAider = FirstAidMath.isFirstAider(p685.roleId, Arsenal.role(p685.roleId), 0, true);

        return;
    end;

    local v687 = false;

    for _, v in u61 do
        if not v687 then
            if v.firstAider == true then
                local v688 = BrainLogic.kindOf(v.mind, v.body) == "Dead";
                v687 = not v688;
            else
                v687 = false;
            end;
        end;
    end;

    p685.firstAider = FirstAidMath.isFirstAider(p685.id, Arsenal.role(p685.id), #u61 + 1, v687);
end;

local function armIn(p689) -- Line: 2830
    -- upvalues: u77 (ref), applyKit (copy), u2 (copy)
    if u77 then
        applyKit(p689);
    end;

    if p689.firstAider then
        u2.hooks.firstAider(p689);
    end;
end;

function u2.add(p690) -- Line: 2839
    -- upvalues: u96 (ref), u67 (ref), u1 (copy), u2 (copy), roleIn (copy), u61 (copy), rebuildHash (copy), u77 (ref), applyKit (copy)
    u96 = u96 + 1;
    p690.id = u96;
    p690.lastThink = u67;
    p690.mind.fightBack = u1.fightBack.on;
    local v691;

    if p690.noTurnFor then
        v691 = u67 + p690.noTurnFor;
    else
        v691 = nil;
    end;

    p690.noTurnUntil = v691;
    u1.BondSync.attach(p690);
    p690.nextThink = u67 + u96 % 10 * 0.01;
    local v692;

    if u2.roleKey then
        v692 = u2.roleKey(p690);
    else
        v692 = nil;
    end;

    p690.roleWait = u2.roleKey and v692 == nil and true or nil;

    if p690.roleWait then
        p690.roleId = p690.id;
        p690.firstAider = false;
    else
        roleIn(p690, v692);
    end;

    table.insert(u61, p690);
    rebuildHash();

    if u77 then
        applyKit(p690);
    end;

    if p690.firstAider then
        u2.hooks.firstAider(p690);
    end;
end;

function u2.rekey(p693: any, p694: number?) -- Line: 2860
    -- upvalues: roleIn (copy), u77 (ref), applyKit (copy), u2 (copy)
    if p693.roleWait and not p693.removed then
        p693.roleWait = nil;
        roleIn(p693, p694);

        if u77 then
            applyKit(p693);
        end;

        if p693.firstAider then
            u2.hooks.firstAider(p693);
        end;
    end;
end;

function u2.onSeatScare(p695: function) -- Line: 2870
    -- upvalues: u83 (ref)
    u83 = p695;
end;

function u2.setSeats(p696: table) -- Line: 2874
    -- upvalues: u61 (copy), u82 (ref)
    for _, v in u61 do
        local seat = v.seat;
        local v697 = nil;
        local v698;

        if seat then
            v698 = v;

            for _, v2 in p696 do
                if not (v2.user or (v2.part ~= seat.part or (v2.front - seat.front).Magnitude >= 0.05)) then
                    v697 = v2;
                    break;
                end;
            end;
        else
            v698 = v;
        end;

        if v697 then
            seat.user = nil;
            v697.user = v698;
            v698.seat = v697;
        else
            local seat2 = v698.seat;

            if seat2 then
                seat2.user = nil;
                v698.seat = nil;

                if v698.seated then
                    v698.seated = false;
                    v698:leaveSeat();
                end;
            end;
        end;
    end;

    u82 = p696;
end;

function u2.setWalkRules(p699: function?, p700: function?, p701: table?) -- Line: 2897
    -- upvalues: u2 (copy), u85 (ref), u86 (ref), u87 (ref), u67 (ref), Tune (copy)
    u2.lanePick = p699;
    u85 = p700;
    u86 = p701 or {};
    u87 = u67 + Tune.StrayEveryMin * 0.5;
end;

function u2.setArmed(p702: boolean) -- Line: 2903
    -- upvalues: u77 (ref), u61 (copy), applyKit (copy)
    u77 = p702;

    for _, v in u61 do
        applyKit(v);
    end;
end;

function u2.remove(p703) -- Line: 2910
    -- upvalues: cancelChat (copy), endTask (copy), u67 (ref), Tune (copy), u101 (ref), u80 (copy), u81 (copy), u61 (copy), rebuildHash (copy), u65 (copy)
    cancelChat(p703);
    endTask(p703);
    local ringWatch = p703.ringWatch;

    if ringWatch then
        ringWatch.watchers = ringWatch.watchers - 1;
        p703.ringWatch = nil;
        p703.ringSpot = nil;
    end;

    local seat = p703.seat;

    if seat then
        seat.user = nil;
        p703.seat = nil;

        if p703.seated then
            p703.seated = false;
            p703:leaveSeat();
        end;
    end;

    local life = p703.life;

    if life then
        if life.spot and life.spot.taken == p703 then
            life.spot.taken = nil;
        end;

        p703.life = nil;
        u101 = u101 * 16807 % 2147483647;
        p703.lifeNext = u67 + Tune.LifeGapMin + (Tune.LifeGapMax - Tune.LifeGapMin) * ((u101 - 1) / 2147483646);
    end;

    p703.removed = true;
    p703.foe = nil;
    u80[p703] = nil;
    u81[p703] = nil;
    p703.turnUid = nil;
    local dummy = p703.dummy;

    if dummy and dummy.onPlayer ~= nil then
        dummy.onPlayer = nil;
    end;

    if p703.draggedBy then
        p703.draggedBy = nil;
    end;

    local table_find_ret = table.find(u61, p703);

    if table_find_ret then
        table.remove(u61, table_find_ret);
    end;

    rebuildHash();

    for _, v in u65 do
        if v.agent == p703 then
            v.agent = nil;
        end;

        if v.subject == p703 then
            v.subject = nil;
        end;

        if v.zombie == p703 or v.prey == p703 then
            v.zombie = nil;
            v.prey = nil;
        end;
    end;

    for _, v in u61 do
        if v.subject == p703 then
            v.subject = nil;
        end;

        if v.sawHurtOf == p703 then
            v.sawHurtOf = nil;
        end;

        if v.rescueOf == p703 then
            v.rescueOf = nil;
        end;

        if v.keepFire == p703 then
            v.keepFire = nil;
        end;

        if v.keepZombie == p703 then
            v.keepZombie = nil;
        end;
    end;
end;

function u2.list() -- Line: 2962
    -- upvalues: u61 (copy)
    return u61;
end;

function u2.playerTool() -- Line: 2968
    -- upvalues: u72 (ref)
    return u72.tool;
end;

function u2.seatList() -- Line: 2972
    -- upvalues: u82 (ref)
    return u82;
end;

local function threatsFrom(p704, p705) -- Line: 2979
    -- upvalues: Tune (copy), u72 (ref), u61 (copy), Tune2 (copy), u67 (ref), threatsOn (copy), threat (copy), rushOn (copy)
    local v706;

    if p705 == nil then
        v706 = false;
    else
        v706 = p705.X * p705.X + p705.Z * p705.Z >= Tune.RushSpeed * Tune.RushSpeed;
    end;

    if p704 and (u72.row or v706) then
        for _, v in u61 do
            if not v.wasDead then
                local v707 = v.pos - p704;
                local Magnitude = v707.Magnitude;

                if u72.row and (Magnitude <= Tune2.AimRadius or (u67 - (v.aimSeen or -1000000000) <= Tune.ThreatMemory or u67 - (v.meleeSeen or -1000000000) <= Tune.ThreatMemory)) then
                    threatsOn(v, v707, Magnitude);
                end;

                if v706 then
                    threat(v, rushOn(v, v707, Magnitude), "rushFrom", "rushSeen");
                end;
            end;
        end;
    end;
end;

local function bench(p708: number?, p709: boolean) -- Line: 3001
    -- upvalues: u80 (copy), u81 (copy), u67 (ref), Tune (copy)
    if p709 then
        for i in u80 do
            if p708 == nil or (i.turnUid == nil or i.turnUid == p708) then
                u81[i] = (1 / 0);
                i.benchUid = p708;
                u80[i] = nil;
                i.turnUid = nil;
                local dummy = i.dummy;

                if dummy and dummy.onPlayer ~= nil then
                    dummy.onPlayer = nil;
                end;
            end;
        end;

        return;
    end;

    for i, v in u81 do
        if v == (1 / 0) and (p708 == nil or (i.benchUid == nil or i.benchUid == p708)) then
            u81[i] = u67 + Tune.TurnRest;
        end;
    end;
end;

function u2.setPlayer(p710: any, p711: any, p712: string?, p713: boolean?, p714: boolean?, p715: any, p716: any, p717: any) -- Line: 3019
    -- upvalues: u72 (ref), u73 (ref), Who (copy), Memory (copy), bench (copy), CrowdThings (copy), u81 (copy), u67 (ref), Tune (copy), Tools (copy), DummyLines (copy), threatsFrom (copy)
    u72 = u73;
    u72.who = Who.me();

    if u72.who then
        Memory.me = u72.who.userId;
    end;

    u72.pos = p710;
    u72.dir = p711;
    u72.eye = p715;
    u72.vel = p716;
    u72.head = p717;

    if p713 and not u72.down then
        local who = u72.who;
        bench(who and who.userId or nil, true);

        if p710 then
            CrowdThings.playerDown(p710);
        end;
    elseif u72.down and not p713 then
        local who = u72.who;
        local v718 = who and who.userId or nil;

        for i, v in u81 do
            if v == (1 / 0) and (v718 == nil or (i.benchUid == nil or i.benchUid == v718)) then
                u81[i] = u67 + Tune.TurnRest;
            end;
        end;
    end;

    if p710 then
        CrowdThings.landing(p710, p716);
    end;

    u72.down = p713 == true;
    u72.untouchable = p714 == true;

    if p712 ~= u72.tool then
        u72.tool = p712;
        local v719;

        if p712 then
            v719 = Tools[p712] or nil;
        else
            v719 = nil;
        end;

        u72.row = v719;
        local v720;

        if p712 then
            v720 = DummyLines.SeenTopics[p712] or (DummyLines.ToolTopics[p712] or nil);
        else
            v720 = nil;
        end;

        u72.topic = v720;
    end;

    threatsFrom(p710, p716);
end;

function u2.setOthers() -- Line: 3047
    -- upvalues: u1 (copy), Who (copy), u73 (ref), u72 (ref), bench (copy), CrowdThings (copy), threatsFrom (copy), u81 (copy), u67 (ref), Tune (copy)
    table.clear(u1.rowOf);

    for _, v in Who.crowdRows(u73) do
        u72 = v;
        local v721 = v.who and v.who.userId;
        local v722 = v.down == true;

        if v721 then
            u1.rowOf[v721] = v;
        end;

        if v721 and v722 ~= (u1.downOf[v721] == true) then
            u1.downOf[v721] = v722;
            bench(v721, v722);

            if v722 and v.pos then
                CrowdThings.playerDown(v.pos, v.who or v);
            end;
        end;

        if v.pos then
            CrowdThings.landing(v.pos, v.vel, v.who or v);
        end;

        threatsFrom(v.pos, v.vel);
    end;

    u72 = u73;

    for i, v in u1.downOf do
        if not u1.rowOf[i] then
            u1.downOf[i] = nil;

            if v then
                local v723 = i;

                for i2, v2 in u81 do
                    if v2 == (1 / 0) and (v723 == nil or (i2.benchUid == nil or i2.benchUid == v723)) then
                        u81[i2] = u67 + Tune.TurnRest;
                    end;
                end;
            end;
        end;
    end;
end;

local u724 = false;
local u725 = {
    kind = "",
    topic = "",
    at = (-1 / 0),
    pos = Vector3.new(0, 0, 0)
};

local function share(p726: string, p727: vector, p728: string?, p729: any, p730: vector?, p731: vector?, p732: number?, p733: number?, p734: boolean?) -- Line: 3095
    -- upvalues: u724 (ref), u79 (ref), u725 (copy), u67 (ref), Tune (copy), u1 (copy), Tune2 (copy), u2 (copy)
    if u724 or not (u79 or p726 == "Shot" and p729 ~= nil) then
        return;
    end;

    if u725.kind == p726 and (u725.topic == (p728 or "") and (u67 - u725.at <= Tune.EventMergeSeconds and (u725.pos - p727).Magnitude <= Tune.EventMergeStuds)) then
        u725.at = u67;

        return;
    end;

    local v735 = u1.Soft.client("Tools", "HitFeedback");

    if v735 then
        v735 = v735.others;
    end;

    if not (v735 and v735.seen) then
        return;
    end;

    local v736 = Tune2.SeeRadius * Tune2.SeeRadius;

    for _, v in u2.hooks.bodies() do
        local v737 = v.puppet and v.rig and (not v.rig.destroyed and v.rig.parts) and v.rig.parts.HumanoidRootPart;

        if v737 then
            local v738 = v737.Position.X - p727.X;
            local v739 = v737.Position.Z - p727.Z;

            if v738 * v738 + v739 * v739 <= v736 then
                u725.kind = p726;
                u725.topic = p728 or "";
                u725.at = u67;
                u725.pos = p727;

                if p729 then
                    p729 = p729.dummy;
                end;

                v735.seen(p726, p727, p728, p729, p730, p731, p732, p733, p734);

                return;
            end;
        end;
    end;
end;

function u2.reportEvent(p740: string, p741: any, p742: string?, p743: any, p744: vector?, p745: number?, p746: number?, p747: boolean?) -- Line: 3125
    -- upvalues: u1 (copy), share (copy), u3 (copy)
    u1.report(p740, p741, p742, p743, p744, nil, nil, nil, nil, nil, nil, p745, p746, p747);

    if p740 == "Sight" and typeof(p741) == "Vector3" then
        share(p740, p741, p742, p743, nil);

        return;
    end;

    if p740 == "Car" and (typeof(p741) == "Vector3" and p744) then
        share(p740, p741, p742, nil, nil, p744, p745, p746, p747);

        return;
    end;

    if p740 == "Toy" and (p742 == u3.FALLS and typeof(p741) == "Vector3") then
        share("Sight", p741, p742, p743, nil);
    end;
end;

function u2.heard(u748: number, u749: string, u750: vector, u751: string?, u752: any, u753: vector?, u754: boolean?, u755: vector?, u756: number?, u757: number?, u758: boolean?) -- Line: 3142
    -- upvalues: u724 (ref), u3 (copy), u1 (copy), u79 (ref), u2 (copy)
    u724 = true;
    local success, result = pcall(function() -- Line: 3144
        -- upvalues: u749 (copy), u751 (copy), u3 (ref), u1 (ref), u750 (copy), u752 (copy), u79 (ref), u748 (copy), u755 (copy), u756 (copy), u757 (copy), u758 (copy), u754 (copy), u2 (ref), u753 (copy)
        if u749 == "Sight" and u751 == u3.FALLS then
            u1.report("Toy", u750, u751, u752);

            return;
        end;

        if u749 == "Sight" then
            if u79 then
                u1.report("Sight", u750, u751, u752, nil, nil, nil, nil, nil, nil, u748);
            end;
        else
            if u749 == "Car" and u755 then
                u1.report("Car", u750, u751, nil, u755, nil, nil, nil, nil, nil, u748, u756, u757, u758);

                return;
            end;

            if u749 == "Shot" and u754 then
                u1.report("Shot", u750, u751, nil, nil, "Dummy", nil, nil, nil, nil, false);
                u2.whiz(u750, u753 or u750, nil, true);

                return;
            end;

            if u749 == "Shot" then
                u1.report("Shot", u750, u751, nil, nil, nil, nil, nil, nil, nil, u748);
                u2.whiz(u750, u753 or u750, nil, nil, u748);
            end;
        end;
    end);
    u724 = false;

    if not success then
        error(result, 0);
    end;
end;

function u2.reportDeath(p759: vector, p760: string?, p761: any) -- Line: 3170
    -- upvalues: u1 (copy)
    u1.report("Body", p759, nil, false, nil, p760, nil, nil, nil, nil, p761);
end;

function u1.report(p762: string, p763: any, p764: string?, p765: any, p766: vector?, p767: string?, p768: number?, p769: boolean?, p770: any, p771: any, p772: any, p773: number?, p774: number?, p775: boolean?) -- Line: 3179
    -- upvalues: CrowdThings (copy), u79 (ref), Seen (copy), u65 (copy), u67 (ref), Tune (copy), LifeSpots (copy), Traits (copy), u66 (ref), subjectNear (copy), u61 (copy), seesEvent (copy), Tune2 (copy), wake (copy)
    if p762 == "Spectacle" then
        CrowdThings.burst(p763, p764);

        return;
    end;

    if p762 == "Mine" then
        CrowdThings.placed(p763, p764);

        return;
    end;

    if not (p762 ~= "Sight" and p762 ~= "Car" or u79) then
        return;
    end;

    if p762 == "Car" then
        p764 = Seen.carTopic(p773);
    end;

    local v776 = u65[#u65];

    if v776 and (v776.kind == p762 and not (p768 or (v776.spell or (u67 - v776.at > Tune.EventMergeSeconds or (v776.pos - p763).Magnitude > Tune.EventMergeStuds)))) then
        v776.at = u67;
        v776.topic = v776.topic or p764;
        v776.by = v776.by or p767;

        if v776.uid == nil then
            v776.uid = p772;
        end;

        if v776.zombie ~= p770 then
            v776.zombie = nil;
            v776.prey = nil;
        end;

        return;
    end;

    local v777;

    if p762 == "Toy" then
        v777 = LifeSpots.topicFor(p763, p764);
    else
        v777 = p762 == "Sight" and (p764 == "Water" and (p765 and (p765.mind and not Traits.swims(p765.mind)))) and "CantSwim" or p764;
    end;

    local v778 = LifeSpots.infoAt(p763);

    if v778 then
        v778 = LifeSpots.thingAt(v778, p763);
    end;

    u66 = u66 + 1;

    if #u65 >= Tune.MaxEvents then
        table.remove(u65, 1);
    end;

    local v779;

    if p762 == "Shot" or p762 == "Sight" then
        v779 = false;
    else
        v779 = p762 ~= "Car";
    end;

    local v780 = {
        id = u66,
        kind = p762,
        pos = p763,
        topic = v777,
        at = u67,
        born = u67,
        agent = p765 or nil
    };
    local v781;

    if p765 == false then
        v781 = nil;
    elseif p765 then
        v781 = p765;
    elseif v779 then
        v781 = subjectNear(p763);
    else
        v781 = nil;
    end;

    v780.subject = v781;
    local v782;

    if v778 then
        v782 = v778.kind;
    else
        v782 = v778;
    end;

    v780.thing = v782;
    v780.by = p767;
    v780.uid = p772;
    v780.spell = p768;
    v780.vel = p766;
    v780.speed = not p766 and 0 or Vector3.new(p766.X, 0, p766.Z).Magnitude;
    v780.half = p773;
    v780.ahead = p774;
    v780.air = p775 == true;
    v780.thingRef = v778;
    v780.just = p769;
    v780.zombie = p770;
    v780.prey = p771;
    table.insert(u65, v780);

    if p765 and (not p765.wasDead and p765.mind) then
        CrowdThings.fearLearn(p765, v780);
    end;

    local v783 = p762 == "Car";

    for _, v in u61 do
        local v784;

        if v783 and not v.wasDead then
            v784 = CrowdThings.carWake(v, v780);
        else
            v784 = nil;
        end;

        if not v.wasDead and (seesEvent(v, v780) or (v784 ~= nil or v783 and (v.pos - p763).Magnitude <= Tune2.SeeRadius)) then
            wake(v, Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (v.id * 0.6180339887 % 1) + (v784 or 0));
        end;
    end;
end;

function u2.reportHit(p785: any, p786: any, p787: string?, p788: boolean?, p789: boolean?, p790: number?) -- Line: 3247
    -- upvalues: u67 (ref), wake (copy), u73 (ref), u1 (copy), u3 (copy), playerInRing (copy), DummyLines (copy), Memory (copy), u79 (ref), CrowdThings (copy), u2 (copy), HelperFlee (copy), u61 (copy), Tune (copy), endTask (copy), reactDelay (copy), u77 (ref), Tune2 (copy)
    if p785 and p788 ~= nil then
        p785.crowdHitAt = u67;
        wake(p785, 0);
    end;

    local v791 = p788 and true or p790;
    local v792 = p790 and true or p788;

    if p785 and (p785.ringFight and not v792) then
        return;
    end;

    local v793;

    if p785 then
        v793 = p785.ringFight;
    else
        v793 = p785;
    end;

    local v794;

    if v791 == true then
        v794 = u73;
    elseif v791 then
        v794 = u1.rowOf[v791];
    else
        v794 = nil;
    end;

    if p785 and v794 then
        local who = v794.who;
        p785.crowdRow = v794;
        p785.crowdWho = who;
        local who2 = v794.who;
        local v795 = u67 + u3.HIT_HOLD;
        p785.threatBy = v794;
        p785.threatWho = who2;
        p785.threatAt = u67;
        p785.hitUntil = v795;
        u1.answer(p785, v794);
    end;

    if v793 and (v794 and playerInRing(v793.ring, v794)) then
        v793.onPlayer = v791;
    end;

    local v796 = p787 and DummyLines.ToolTopics[p787] or nil;

    if p785 and (v796 and v792 ~= nil) then
        p785.hitTopic = v796;
        p785.hitAt = u67;
    end;

    local v797 = v792 and "Player" or ((p789 or v792 == nil) and "Dummy" or "World");

    if p785 and v792 ~= nil then
        p785.lastBy = v797;
        p785.lastUid = p790;
    end;

    if p785 and (v792 and p785.mind) then
        Memory.note(p785.mind, "Hurt", u67, u79, p790);
        p785.provokedAt = u67;
    end;

    local v798;

    if v792 == true then
        v798 = u79;

        if v798 then
            if p785 then
                if p785.mind == nil then
                    v798 = false;
                else
                    v798 = CrowdThings.trouble(p785);
                end;
            else
                v798 = p785;
            end;
        end;
    else
        v798 = false;
    end;

    if v798 then
        CrowdThings.justAt = u67;
        CrowdThings.justPos = p786;
        local v799 = p785.foe or p785.preyAgent;

        if v799 and (v799 ~= p785 and not (v799.removed or v799.wasDead)) then
            u2.helped(v799, p790, true);
        end;
    end;

    u1.report("Hit", p786, v796, p785, nil, v797, nil, v798 or nil, nil, nil, p790);

    if p785 and (v792 and (u79 and not v798)) then
        HelperFlee.beaten(p785, u61, u67, Tune.DareCourage, endTask, wake, reactDelay);
    end;

    if v792 and (u77 and (u79 and not v798)) then
        for _, v in u61 do
            if v794 and (v.mind.armed and (v.pos - p786).Magnitude <= Tune2.ShootRange) then
                u1.answer(v, v794);
                v.mind.shootLeft = Tune2.ShootAnger;
                wake(v, Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (v.id * 0.6180339887 % 1));
            end;
        end;
    end;
end;

local u800 = {};

function u2.onShot(u801: function) -- Line: 3312
    -- upvalues: u800 (copy)
    table.insert(u800, u801);

    return function() -- Line: 3314
        -- upvalues: u800 (ref), u801 (copy)
        local table_find_ret = table.find(u800, u801);

        if table_find_ret then
            table.remove(u800, table_find_ret);
        end;
    end;
end;

function u2.shot(p802: vector, p803: vector, p804: string?, p805: any) -- Line: 3322
    -- upvalues: u800 (copy), CrowdThings (copy), u67 (ref), Tune (copy), u1 (copy), DummyLines (copy), u2 (copy), share (copy)
    for _, v in u800 do
        v(p802, p803);
    end;

    local v806;

    if p805 == nil and (CrowdThings.justAt == u67 and CrowdThings.justPos ~= nil) then
        v806 = (p803 - CrowdThings.justPos).Magnitude <= Tune.JustReach;
    else
        v806 = false;
    end;

    local v807;

    if p804 then
        v807 = DummyLines.SeenTopics[p804] or (DummyLines.ToolTopics[p804] or nil);
    else
        v807 = nil;
    end;

    u1.report("Shot", p802, v807, p805, nil, nil, nil, v806 or nil);
    u2.whiz(p802, p803, p805, nil, p805 == nil and true or nil);

    if not v806 then
        local v808;

        if p804 then
            v808 = DummyLines.SeenTopics[p804] or (DummyLines.ToolTopics[p804] or nil);
        else
            v808 = nil;
        end;

        share("Shot", p802, v808, p805, p803);
    end;
end;

function u2.whiz(p809: vector, p810: vector, p811: any, p812: boolean?, p813: any) -- Line: 3341
    -- upvalues: u79 (ref), Tune (copy), u61 (copy), u67 (ref), u1 (copy), wake (copy)
    if p811 == nil and not (p812 or u79) then
        return;
    end;

    local v814 = p810 - p809;
    local v815 = v814:Dot(v814);
    local v816 = Tune.WhizRadius * Tune.WhizRadius;

    for _, v in u61 do
        if v ~= p811 and (v.crowdHitAt ~= u67 and not v.wasDead) then
            local v817 = v.pos - p809;
            local v818;

            if v815 > 0 then
                local v819 = v817:Dot(v814) / v815;
                v818 = math.clamp(v819, 0, 1);
            else
                v818 = 0;
            end;

            local v820 = v817 - v814 * v818;

            if v820:Dot(v820) <= v816 then
                if not v.whizAt or u67 - v.whizAt > Tune.ThreatMemory then
                    local v821 = (v.whizN or 0) + 1;
                    v.whizStart = u67;
                    v.whizN = v821;
                end;

                local v822;

                if p811 == nil and not p812 then
                    v822 = u1.rowFor(p813);
                else
                    v822 = nil;
                end;

                v.whizAt = u67;
                v.whizFrom = p809;
                v.whizByPlayer = v822 ~= nil;

                if v822 and v.mind.armed then
                    u1.answer(v, v822);
                end;

                wake(v, v.whizStart + (Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (v.id * 0.6180339887 % 1)) - u67);
            end;
        end;
    end;
end;

u2.mineWay = CrowdThings.mineWay;
u3.PREY_NEAR = 4;

function u2.charge(p823: vector, p824: vector, p825: string?, p826: any, p827: any) -- Line: 3373
    -- upvalues: u1 (copy), u79 (ref), u67 (ref), HelperFlee (copy), u61 (copy), u3 (copy)
    u1.report("Animal", p823:Lerp(p824, 0.5), p825, nil, nil, nil, nil, nil, p826, p827);

    if p826 or not u79 then
        return;
    end;

    local v828 = u67 + HelperFlee.CALM;

    for _, v in u61 do
        local v829 = v.pos.X - p824.X;
        local v830 = v.pos.Z - p824.Z;

        if v829 * v829 + v830 * v830 <= u3.PREY_NEAR * u3.PREY_NEAR then
            v.helpAgainAt = math.max(v.helpAgainAt or 0, v828);
            v.reviveAgainAt = math.max(v.reviveAgainAt or 0, v828);
            v.handUpAgainAt = math.max(v.handUpAgainAt or 0, v828);
        end;
    end;
end;

function u2.setFighter(p831: boolean) -- Line: 3392
    -- upvalues: u74 (ref)
    u74 = p831;
end;

function u2.setFightBack(p832: boolean) -- Line: 3397
    -- upvalues: u1 (copy), u61 (copy)
    u1.fightBack.on = p832;

    for _, v in u61 do
        v.mind.fightBack = p832;
    end;
end;

function u2.setHurtsPlayer(p833: boolean) -- Line: 3405
    -- upvalues: u2 (copy)
    u2.hurtsPlayer = p833;
end;

function u2.setBrawl(p834: boolean) -- Line: 3409
    -- upvalues: u75 (ref), u69 (ref), u61 (copy)
    u75 = p834;
    u69 = 0;

    if not p834 then
        for _, v in u61 do
            v.foe = nil;
            v.mind.grudgeLeft = 0;
        end;
    end;
end;

function u2.setGraves(p835: boolean) -- Line: 3422
    -- upvalues: u78 (ref)
    u78 = p835;
end;

function u2.graves() -- Line: 3426
    -- upvalues: u78 (ref)
    return u78;
end;

function u2.setReactions(p836: boolean) -- Line: 3433
    -- upvalues: u79 (ref)
    u79 = p836;
end;

function u2.reactions() -- Line: 3437
    -- upvalues: u79 (ref)
    return u79;
end;

function u2.takesSide(p837, p838) -- Line: 3443
    -- upvalues: u67 (ref), Tune (copy), CrowdThings (copy)
    if p837.foe == p838 or (p838.foe == p837 or p837.ringFight ~= nil and p837.ringFight == p838.ringFight) then
        return false;
    end;

    if p837.hurtBy == p838 and u67 - (p837.hurtByAt or (-1 / 0)) <= Tune.HurtByMemory then
        return false;
    end;

    return p838.mind == nil and true or not CrowdThings.trouble(p838);
end;

function u2.helped(p839: any, p840: number?, p841: boolean?) -- Line: 3456
    -- upvalues: u67 (ref), Memory (copy), u79 (ref), MedicSeek (copy), wake (copy), Tune (copy)
    if not (p839 and (not p839.removed and p839.mind)) then
        return;
    end;

    if not p841 then
        p839.tendedAt = u67;
    end;

    local v842 = Memory.note(p839.mind, "Helped", u67, u79, p840);
    p839.mind.thankUid = p840;

    if p839.seekMedic then
        local v843 = u67 + MedicSeek.Tune.Rest;
        p839.seekMedic = nil;
        p839.medicRest = v843;
    end;

    if v842 and (p839.rig and p839.rig.held == true) then
        p839.mind.thanksDue = v842;

        return;
    end;

    if v842 then
        local mind = p839.mind;
        local mind2 = p839.mind;
        local math_min_ret = math.min(p839.mind.sayIn, Memory.Tune.ThanksIn);
        mind.topic = v842;
        mind2.sayIn = math_min_ret;
        wake(p839, Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (p839.id * 0.6180339887 % 1));
    end;
end;

function u2.letGo(p844: any, p845: boolean) -- Line: 3480
    -- upvalues: Memory (copy), wake (copy), Tune (copy)
    local v846 = p844 and not p844.removed and p844.mind;
    local v847;

    if v846 then
        v847 = v846.thanksDue;
    else
        v847 = v846;
    end;

    if not v847 then
        return;
    end;

    v846.thanksDue = nil;

    if p845 then
        local math_min_ret = math.min(v846.sayIn, Memory.Tune.ThanksIn);
        v846.topic = v847;
        v846.sayIn = math_min_ret;
        wake(p844, Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (p844.id * 0.6180339887 % 1));
    end;
end;

u3.BY_NAME = {
    Thanks = "ThanksName",
    WarmGreet = "WarmGreetName",
    Wary = "WaryName",
    FriendGreet = "FriendGreetName"
};
u3.BACK = {
    WarmGreet = "BackWarm",
    FriendGreet = "BackWarm",
    Wary = "BackGrudge"
};

function u1.farFrom(p848: number, p849: vector, p850: vector, p851: number) -- Line: 3500
    -- upvalues: Memory (copy), u73 (ref), u1 (copy)
    local v852;

    if p848 == Memory.me then
        v852 = u73;
    else
        v852 = u1.rowOf[p848];
    end;

    if v852 then
        v852 = v852.pos;
    end;

    local v853;

    if v852 == nil then
        v853 = true;
    elseif p851 < (v852 - p849).Magnitude then
        v853 = p851 < (v852 - p850).Magnitude;
    else
        v853 = false;
    end;

    return v853;
end;

function u1.displayOf(p854: number) -- Line: 3505
    -- upvalues: Who (copy)
    for _, v in Who.list() do
        if v.userId == p854 then
            local player = v.player;

            if player then
                player = player.DisplayName;
            end;

            if type(player) == "string" and player ~= "" then
                return player;
            end;

            return nil;
        end;
    end;

    return nil;
end;

function u1.toHim(p855: any, p856: string?, p857: number?) -- Line: 3515
    -- upvalues: u3 (copy), u72 (ref), Memory (copy), u1 (copy), Tune (copy)
    local v858;

    if p856 then
        v858 = u3.BY_NAME[p856];
    else
        v858 = p856;
    end;

    if not (v858 and p855.mind) then
        return nil, nil;
    end;

    if not p857 then
        local v859;

        if p856 == "Thanks" then
            v859 = p855.mind.thankUid;
        else
            v859 = nil;
        end;

        p857 = v859 or (u72.who and u72.who.userId or Memory.me);
    end;

    local v860 = u1.displayOf(p857);

    if not v860 then
        return nil, nil;
    end;

    local v861 = Memory.recOf(p855.mind, p857);

    if v861 and (v861.back and u3.BACK[p856]) then
        v861.back = nil;

        return u3.BACK[p856], v860;
    end;

    if v861 then
        v861.said = (v861.said or 0) + 1;

        if v861.said % Tune.NameEvery ~= 0 then
            return nil, nil;
        end;
    end;

    return v858, v860;
end;

u2.toHim = u1.toHim;

function u1.hisHand(p862) -- Line: 3543
    -- upvalues: u1 (copy)
    local dummy = p862.dummy;
    local v863;

    if dummy then
        v863 = u1.Soft.probe("Dummies", "DummyBody");
    else
        v863 = dummy;
    end;

    return not v863 or v863.credited(dummy) == true;
end;

function u1.otherBy(p864) -- Line: 3551
    -- upvalues: u1 (copy)
    local dummy = p864.dummy;
    local v865;

    if dummy then
        v865 = u1.Soft.probe("Dummies", "DummyBody");
    else
        v865 = dummy;
    end;

    if v865 then
        return v865.otherBy(dummy);
    end;

    local v866 = nil;

    for i in u1.rowOf do
        if v866 then
            return nil;
        end;

        v866 = i;
    end;

    return v866;
end;

u2.grudge = u1.grudge;
u2.known = CrowdThings.known;

function u2.fears(p867: any, p868: vector) -- Line: 3574
    -- upvalues: Fear (copy), CrowdThings (copy), u67 (ref), u79 (ref)
    return Fear.at(CrowdThings.fears, p867.id, p868, u67, 0, u79) ~= nil;
end;

function u2.setSky(p869: string, p870: string) -- Line: 3581
    -- upvalues: u72 (ref), CrowdThings (copy)
    local v871 = u72.sky == "Rain" and true or u72.sky == "Storm";
    u72.sky = p869;
    u72.time = p870;

    if (p869 == "Rain" and true or p869 == "Storm") and (not v871 and u72.pos) then
        CrowdThings.skyLook("Rain");
    end;
end;

function u2.thunder() -- Line: 3591
    -- upvalues: CrowdThings (copy)
    CrowdThings.skyLook("Thunder");
end;

function u2.arrived(p872) -- Line: 3597
    -- upvalues: CrowdThings (copy), Who (copy), u73 (ref), u79 (ref), u67 (ref), Tune (copy), u61 (copy), BrainLogic (copy), Tune2 (copy), u3 (copy), u101 (ref)
    for i = #CrowdThings.graves, 1, -1 do
        local v873;

        if p872 and CrowdThings.graves[i].name == p872.name then
            table.remove(CrowdThings.graves, i);
            v873 = i;
        else
            v873 = i;
        end;
    end;

    local pos = Who.crowdFor(p872 and (p872.pos or Vector3.new(0, 0, 0)) or Vector3.new(0, 0, 0), u73).pos;

    if not (u79 and (p872 and (p872.pos and (pos and (u67 >= Tune.ArriveFrom and (p872.pos - pos).Magnitude <= Tune.ArriveNear))))) then
        return;
    end;

    for _, v in u61 do
        if v ~= p872 and (CrowdThings.awake(v, true) and (BrainLogic.CalmStates[v.mind.state] and ((v.pos - p872.pos).Magnitude <= Tune.ArriveReach and CrowdThings.faces(v, p872.pos, Tune2.GlanceViewCos)))) then
            u101 = u101 * 16807 % 2147483647;
            CrowdThings.see(v, p872.pos + u3.EYES, Tune.MineSeconds, (u101 - 1) / 2147483646 < Tune.ArriveSay and "Arrived" or nil, false);
        end;
    end;
end;

function u2.setDisco(p874: boolean) -- Line: 3616
    -- upvalues: u76 (ref)
    u76 = p874;
end;

function u2.setBees(p875: table?) -- Line: 3621
    -- upvalues: u88 (ref)
    u88 = p875;
end;

function u2.setGraveyard(p876, p877) -- Line: 3626
    -- upvalues: u89 (ref), CrowdThings (copy)
    u89 = p876 and {
        pos = p876,
        route = p877
    } or nil;
    table.clear(CrowdThings.graves);
end;

function u2.setTimeScale(p878: number) -- Line: 3631
    -- upvalues: u91 (ref)
    u91 = p878;
end;

function u2.setFrozen(p879: boolean) -- Line: 3635
    -- upvalues: u92 (ref)
    u92 = p879;
end;

function u2.stats() -- Line: 3639
    -- upvalues: u61 (copy), u71 (ref), u93 (copy), u65 (copy)
    return {
        agents = #u61,
        thinks = u71,
        chats = #u93,
        events = #u65
    };
end;

function u2.claim(p880) -- Line: 3645
    -- upvalues: cancelChat (copy), u67 (ref), Tune (copy), u101 (ref)
    cancelChat(p880);
    local life = p880.life;

    if life then
        if life.spot and life.spot.taken == p880 then
            life.spot.taken = nil;
        end;

        p880.life = nil;
        u101 = u101 * 16807 % 2147483647;
        p880.lifeNext = u67 + Tune.LifeGapMin + (Tune.LifeGapMax - Tune.LifeGapMin) * ((u101 - 1) / 2147483646);
    end;

    local ringWatch = p880.ringWatch;

    if ringWatch then
        ringWatch.watchers = ringWatch.watchers - 1;
        p880.ringWatch = nil;
        p880.ringSpot = nil;
    end;

    p880.joinPos = nil;

    if p880.mind.calm == "Sit" and not p880.seated then
        p880.mind.calm = "Idle";
    end;
end;

function u2.setFoe(p881, p882) -- Line: 3656
    p881.foe = p882;
    p881.foeHeld = nil;
end;

function u2.onHim(p883: table, p884: table) -- Line: 3664
    -- upvalues: u73 (ref), u80 (copy), Who (copy), u2 (copy)
    table.clear(p883);
    table.clear(p884);
    local who = u73.who;

    if who then
        who = who.userId;
    end;

    for i in u80 do
        if not (i.removed or i.turnUid ~= nil and i.turnUid ~= who) then
            table.insert(p883, i);
        end;
    end;

    if who == nil or Who.count() < 2 then
        return;
    end;

    for _, v in u2.hooks.bodies() do
        if v.puppet and v.onPlayer == who then
            table.insert(p884, v);
        end;
    end;
end;

function u2.reactDelay(p885) -- Line: 3683
    -- upvalues: Tune (copy)
    return Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (p885.id * 0.6180339887 % 1);
end;

function u2.sendHelper(p886: any, p887: any, p888: string, p889: any) -- Line: 3689
    -- upvalues: canCarry (copy), wantsReviver (copy), u2 (copy), giveTask (copy), wantsHelper (copy), danger (copy), safePlace (copy), wake (copy), Tune (copy)
    if p886 == p887 or (p887.removed or (p886.task or not canCarry(p886))) then
        return false;
    end;

    if p888 == "Revive" then
        if p887.reviver or not wantsReviver(p887) then
            return false;
        end;

        u2.claim(p886);
        giveTask(p886, {
            kind = "Revive",
            ghosted = true,
            target = p887
        });
        p887.reviver = p886;
        p887.unghostBy = nil;
        p887:setGhost(true);
    else
        if p887.helper or not wantsHelper(p887, true) then
            return false;
        end;

        u2.claim(p886);
        local v890;

        if p887.pullNeed == nil then
            v890 = false;
        else
            v890 = danger(p887.pos);
        end;

        p887.danger = v890;
        local v891 = {
            kind = "Help",
            byHim = true,
            target = p887
        };

        if not p889 then
            if p887.mind.grounded then
                p889 = safePlace(p887);
            else
                p889 = nil;
            end;
        end;

        v891.safePos = p889;
        giveTask(p886, v891);
        p887.helper = p886;
    end;

    wake(p886, Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (p886.id * 0.6180339887 % 1));

    return true;
end;

function u2.isFree(p892: any, p893: boolean?, p894: boolean?) -- Line: 3718
    -- upvalues: u1 (copy)
    return u1.freeOf(p892, p893 == true, p894);
end;

function u2.sinceThink(p895) -- Line: 3723
    -- upvalues: u67 (ref)
    return u67 - (p895.lastThink or u67);
end;

function u2.actOf(p896) -- Line: 3731
    -- upvalues: u67 (ref)
    local mind = p896.mind;

    if not mind or p896.removed then
        return nil;
    end;

    local life = p896.life;

    return mind.state == "Sit" and p896.seat and {
        kind = "Sit",
        pos = p896.pos
    } or (life and (life.kind == "Watch" or (life.kind == "View" or life.kind == "People")) and u67 < life.untilAt and {
        kind = "Life",
        lifeKind = life.kind,
        pos = life.pos,
        look = life.look,
        left = life.untilAt - u67
    } or (p896.foe and not p896.foe.removed and {
        kind = "Fight",
        foe = p896.foe
    } or (p896.threatBy and (p896.threatBy.who and u67 < (p896.hitUntil or 0)) and {
        kind = "Fight",
        player = p896.threatBy.who.userId,
        left = p896.hitUntil - u67
    } or (mind.state == "Wander" and {
        kind = "Wander",
        pos = p896.pos
    } or nil))));
end;

function u2.resumeAct(p897, p898) -- Line: 3753
    -- upvalues: startLife (copy), u2 (copy), u1 (copy), u72 (ref), u67 (ref)
    local mind = p897.mind;

    if not (mind and (not p897.removed and type(p898) == "table")) then
        return false;
    end;

    if p898.kind == "Sit" then
        mind.calm = "Sit";

        return true;
    end;

    if p898.kind == "Life" and (typeof(p898.pos) == "Vector3" and (typeof(p898.look) == "Vector3" and (type(p898.left) == "number" and p898.left > 1))) then
        startLife(p897, p898.lifeKind, nil, p898.pos, p898.look, p898.left);
        mind.calm = "Life";

        return true;
    end;

    if p898.kind == "Fight" and (p898.foe and not p898.foe.removed) then
        u2.setFoe(p897, p898.foe);

        return true;
    end;

    if p898.kind ~= "Fight" or (type(p898.player) ~= "number" or type(p898.left) ~= "number") then
        if p898.kind ~= "Wander" then
            return false;
        end;

        mind.calm = "Wander";

        return true;
    end;

    local v899 = u1.rowOf[p898.player];

    if not v899 then
        if u72.who and u72.who.userId == p898.player then
            v899 = u72;
        else
            v899 = nil;
        end;
    end;

    if not v899 then
        return false;
    end;

    local who = v899.who;
    local v900 = u67 + p898.left;
    p897.threatBy = v899;
    p897.threatWho = who;
    p897.threatAt = u67;
    p897.hitUntil = v900;

    return true;
end;

function u2.wake(p901: any, p902: number?) -- Line: 3784
    -- upvalues: wake (copy), Tune (copy)
    wake(p901, p902 or Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (p901.id * 0.6180339887 % 1));
end;

function u2.felt(p903: any, p904: boolean?, p905: string?, p906: string?, p907: number?) -- Line: 3794
    -- upvalues: wake (copy), u79 (ref), Seen (copy), u1 (copy), Memory (copy), u67 (ref), Tune2 (copy), u61 (copy), Tune (copy)
    if p903.wasDead and p905 == "Frost" then
        wake(p903, 0);
    end;

    if not p903.wasDead then
        wake(p903, 0);
        local v908 = p905 and u79 and Seen.ofFelt(p905);
        local v909;

        if p906 == "Other" then
            v909 = p907 or (u1.otherBy(p903) or false);
        else
            v909 = nil;
        end;

        if v908 then
            local v910;

            if p906 == "Player" or p906 == "Other" then
                v910 = "Player";
            elseif p906 == "Dummy" then
                v910 = p906;
            else
                v910 = p906 and "World" or nil;
            end;

            u1.report("Sight", p903.pos, v908, p903, nil, v910, nil, nil, nil, nil, v909);
        end;

        local v911 = p903.mind and Seen.deedOfFelt(p905);

        if v911 and (p906 == "Player" and (p905 ~= "Knock" or u1.hisHand(p903)) or p906 == "Other" and v909) then
            Memory.note(p903.mind, v911, u67, u79, v909 or nil);
        end;
    end;

    if p904 and u79 then
        p903.burnAt = u67;
        local v912 = Tune2.FireRadius * Tune2.FireRadius;

        for _, v in u61 do
            if v ~= p903 and not v.wasDead then
                local v913 = v.pos.X - p903.pos.X;
                local v914 = v.pos.Z - p903.pos.Z;

                if v913 * v913 + v914 * v914 <= v912 then
                    wake(v, Tune.ReactMin + (Tune.ReactMax - Tune.ReactMin) * (v.id * 0.6180339887 % 1));
                end;
            end;
        end;
    end;
end;

function u2.alerted(p915) -- Line: 3832
    -- upvalues: u67 (ref)
    local v916;

    if p915.alertUntil == nil then
        v916 = false;
    else
        v916 = u67 < p915.alertUntil;
    end;

    return v916;
end;

function u2.setLife(p917: boolean) -- Line: 3838
    -- upvalues: u97 (ref), u61 (copy), u67 (ref), Tune (copy), u101 (ref)
    u97 = p917;

    if not p917 then
        for _, v in u61 do
            local life = v.life;

            if life then
                if life.spot and life.spot.taken == v then
                    life.spot.taken = nil;
                end;

                v.life = nil;
                u101 = u101 * 16807 % 2147483647;
                v.lifeNext = u67 + Tune.LifeGapMin + (Tune.LifeGapMax - Tune.LifeGapMin) * ((u101 - 1) / 2147483646);
            end;
        end;
    end;
end;

function u2.lifeStats() -- Line: 3848
    -- upvalues: u61 (copy)
    local v918 = {};

    for _, v in u61 do
        local state = v.mind.state;

        if state == "Life" and v.life then
            state = "Life:" .. v.life.kind;
        end;

        v918[state] = (v918[state] or 0) + 1;
    end;

    return v918;
end;

function u2._testReset() -- Line: 3860
    -- upvalues: u101 (ref), u96 (ref), u83 (ref), u2 (copy), u95 (copy), u61 (copy), u62 (copy), u63 (copy), u64 (copy), u65 (copy), u93 (copy), u94 (copy), u100 (copy), u66 (ref), u67 (ref), u68 (ref), u69 (ref), u70 (ref), u71 (ref), CrowdChat (copy), u72 (ref), u73 (ref), u80 (copy), u81 (copy), u1 (copy), u74 (ref), u75 (ref), u76 (ref), u77 (ref), u88 (ref), u89 (ref), u90 (ref), u91 (ref), u92 (ref), u78 (ref), u79 (ref), u84 (copy), u82 (ref), u85 (ref), u86 (ref), u87 (ref), u97 (ref), LifeSpots (copy), CrowdThings (copy)
    u101 = 987654;
    u96 = 0;
    u83 = nil;
    u2.roleKey = nil;
    table.clear(u95);
    table.clear(u61);
    table.clear(u62);

    for _, v in u63 do
        table.clear(v);
    end;

    table.clear(u64);
    table.clear(u65);
    table.clear(u93);
    table.clear(u94);
    table.clear(u100);
    u66 = 0;
    u67 = 0;
    u68 = 0;
    u69 = 0;
    u70 = 0;
    u71 = 0;
    CrowdChat.reset();
    u72 = {
        pos = nil,
        dir = nil,
        eye = nil,
        tool = nil,
        down = false,
        untouchable = false
    };
    u73 = u72;
    table.clear(u80);
    table.clear(u81);
    u1.onAt = (-1 / 0);
    table.clear(u1.onCount);
    table.clear(u1.onLower);
    table.clear(u1.downOf);
    table.clear(u1.rowOf);

    function u2.hooks.bodies() -- Line: 3890
        -- upvalues: u2 (ref)
        return u2.NoMines;
    end;

    function u2.hooks.refereeOf() -- Line: 3893
        return nil;
    end;

    function u2.hooks.idOf() -- Line: 3896
        return nil;
    end;

    function u2.hooks.stepClear() -- Line: 3899
        return true;
    end;

    u74 = false;
    u75 = false;
    u76 = false;
    u77 = false;
    u88 = nil;
    u89 = nil;
    u90 = 0;
    u91 = 1;
    u92 = false;
    local fightBack = u1.fightBack;
    local fightBack2 = u1.fightBack;
    local Random_new_ret = Random.new(1);
    fightBack.on = false;
    fightBack2.dice = Random_new_ret;
    u78 = true;
    u79 = true;
    table.clear(u84);
    u82 = {};
    u1.ringIn = 0;
    u85 = nil;
    u2.lanePick = nil;
    u86 = {};
    u87 = 0;
    u97 = false;
    LifeSpots._testReset();
    u2.hurtsPlayer = false;

    function u2.hooks.flags() -- Line: 3911
    end;

    function u2.hooks.lookAway() -- Line: 3912
        return nil;
    end;

    function u2.hooks.grave() -- Line: 3915
    end;

    function u2.hooks.graveSpot() -- Line: 3916
        return nil;
    end;

    function u2.hooks.removeCorpse() -- Line: 3917
    end;

    function u2.hooks.punchPlayer() -- Line: 3918
    end;

    function u2.hooks.sizeMove() -- Line: 3919
    end;

    function u2.hooks.sizeThink() -- Line: 3920
    end;

    function u2.hooks.spotClear() -- Line: 3921
        return true;
    end;

    function u2.hooks.deckSpots() -- Line: 3924
        return {};
    end;

    function u2.hooks.floorAt() -- Line: 3927
        return nil;
    end;

    function u2.hooks.canSee() -- Line: 3930
        return true;
    end;

    function u2.hooks.mines() -- Line: 3933
        -- upvalues: u2 (ref)
        return u2.NoMines;
    end;

    function u2.hooks.holding() -- Line: 3936
        return nil;
    end;

    CrowdThings.holding = nil;
    CrowdThings.holdN = 0;
    CrowdThings.heldAt = (-1 / 0);
    CrowdThings.downAt = nil;
    CrowdThings.fallV = 0;
    table.clear(CrowdThings.fears);
    table.clear(CrowdThings.graves);
    CrowdThings.justAt = nil;
    CrowdThings.justPos = nil;
end;

CrowdChat.bind({
    chats = u93,
    agents = u61,
    T = Tune,

    now = function() -- Line: 3947, Name: now
        -- upvalues: u67 (ref)
        return u67;
    end,

    othersReact = function() -- Line: 3950, Name: othersReact
        -- upvalues: u79 (ref)
        return u79;
    end,

    stateOf = stateOf,
    cancelChat = cancelChat,

    secondsOf = function(p919: string) -- Line: 1539, Name: secondsOf
        -- upvalues: Tune (copy)
        return math.clamp(#p919 / Tune.CharsPerSecond, Tune.SpeechMinSeconds, Tune.SpeechMaxSeconds);
    end,

    slotOf = function(p920: number) -- Line: 1530, Name: slotOf
        -- upvalues: u94 (copy)
        local v921 = u94[p920];

        if not v921 then
            v921 = {
                untilAt = 0,
                urgent = false
            };
            u94[p920] = v921;
        end;

        return v921;
    end,

    speechKey = function(p922) -- Line: 1526, Name: speechKey
        -- upvalues: Tune (copy)
        local Z = p922.pos.Z;
        local SpeechGroup = Tune.SpeechGroup;
        local v923 = math.floor(p922.pos.X / SpeechGroup) * 100003 + math.floor(Z / SpeechGroup);

        return v923 - v923 ~= 0 and 0 or v923;
    end,

    dice = dice,
    LineFit = LineFit,
    lineContext = lineContext,
    nextLine = nextLine,
    Things = CrowdThings,
    isFree = isFree,
    inTrouble = inTrouble,
    kindOf = kindOf,
    DummyLines = DummyLines,
    contextInto = contextInto,
    lineCtx = u98,
    lineCtxB = v99,
    nearest = nearest,
    Chains = Chains,
    U2 = u1,
    trySay = trySay
});
CrowdRing.bind({
    agents = u61,
    fights = u84,
    T = Tune,
    B = Tune2,

    now = function() -- Line: 3960, Name: now
        -- upvalues: u67 (ref)
        return u67;
    end,

    canCarry = canCarry,
    isCorpse = isCorpse,
    isZombie = isZombie,
    kindOf = kindOf,
    isFree = isFree,
    cancelChat = cancelChat,
    dice = dice,
    endTask = endTask,
    leaveSeat = leaveSeat,

    leaveRopes = function(p924) -- Line: 1159, Name: leaveRopes
        local ringWatch = p924.ringWatch;

        if ringWatch then
            ringWatch.watchers = ringWatch.watchers - 1;
            p924.ringWatch = nil;
            p924.ringSpot = nil;
        end;
    end,

    BrainLogic = BrainLogic,
    Arsenal = Arsenal,
    applyKit = applyKit,
    joiner = u1.ringJoiner,
    ringPlayer = ringPlayer,

    rules = function() -- Line: 3967, Name: rules
        -- upvalues: u74 (ref), u1 (copy), u77 (ref)
        return u74 or u1.fightBack.on, u77;
    end
});
u2.startRingFight = CrowdRing.start;
u2.ringPair = CrowdRing.pair;
u2.endRingFight = CrowdRing.stop;
u2.ringTool = CrowdRing.toolHit;
u1.BondSync.crowd = u2;

return u2;
