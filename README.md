
import React, { useState, useEffect, useMemo } from 'react';
import { 
  Leaf, Flame, Droplets, Droplet, BookOpen, FlaskConical, 
  Eraser, Sparkles, ShieldPlus, Heart, Activity, 
  Coffee, Lock, Info, Hexagon, Beaker, CheckCircle2,
  Hammer, TreePine, Map, Bug, Grape, 
  Moon, Skull, Archive, TestTube, ArrowRight, 
  ShieldAlert, Microscope, Database, Fingerprint, Dna, 
  Cross, AlertTriangle, ZapOff, Play, ChevronRight, 
  Network, Compass, Eye, Sun, Search, Lightbulb
} from 'lucide-react';

// ============================================================================
// EFFICACY GRADING SYSTEM (S THROUGH F) & CLAN CANON RANKINGS
// ============================================================================
const GRADE_META = {
  S: {
    label: 'GRADE S — MASTERWORK EFFICACY',
    short: 'S',
    score: 100,
    barColor: 'from-amber-300 via-yellow-300 to-emerald-400',
    badge: 'bg-gradient-to-br from-amber-300 via-yellow-400 to-emerald-400 text-slate-950 border-amber-200 shadow-[0_0_20px_rgba(251,191,36,0.6)]',
    text: 'text-amber-300',
    border: 'border-amber-400/50',
    bg: 'bg-amber-950/35',
    desc: 'Peak biological synergy. Outperforms raw Medicine Cat herbs by 3x–4x in sterility, absorption speed, and survival rate.'
  },
  A: {
    label: 'GRADE A — SUPERIOR CLINICAL CARE',
    short: 'A',
    score: 84,
    barColor: 'from-emerald-400 to-teal-400',
    badge: 'bg-gradient-to-br from-emerald-400 to-teal-500 text-slate-950 border-emerald-200 shadow-[0_0_15px_rgba(52,211,153,0.45)]',
    text: 'text-emerald-300',
    border: 'border-emerald-400/45',
    bg: 'bg-emerald-950/30',
    desc: 'Highly dependable remedy with rapid symptom relief and strong protection against secondary infection.'
  },
  B: {
    label: 'GRADE B — CLAN DEN STANDARD',
    short: 'B',
    score: 68,
    barColor: 'from-cyan-400 to-blue-500',
    badge: 'bg-gradient-to-br from-cyan-400 to-blue-500 text-slate-950 border-cyan-200 shadow-[0_0_12px_rgba(34,211,238,0.35)]',
    text: 'text-cyan-300',
    border: 'border-cyan-400/40',
    bg: 'bg-cyan-950/30',
    desc: 'Solid, reliable preparation suitable for everyday battle wounds, mild fevers, and routine camp illnesses.'
  },
  C: {
    label: 'GRADE C — RAW / UNREFINED HERB',
    short: 'C',
    score: 50,
    barColor: 'from-slate-400 to-slate-500',
    badge: 'bg-slate-800 text-slate-200 border-slate-500/60',
    text: 'text-slate-300',
    border: 'border-slate-500/40',
    bg: 'bg-slate-900/55',
    desc: 'Freshly gathered raw state. Works in field emergencies, though much of its medicinal sap stays trapped inside plant fibers.'
  },
  D: {
    label: 'GRADE D — SUPPORT CARRIER / MILD',
    short: 'D',
    score: 32,
    barColor: 'from-orange-400 to-amber-600',
    badge: 'bg-orange-950 text-orange-300 border-orange-500/50',
    text: 'text-orange-300',
    border: 'border-orange-500/40',
    bg: 'bg-orange-950/30',
    desc: 'Low standalone healing power; best used as a liquid solvent, binding matrix, or protective outer seal.'
  },
  F: {
    label: 'GRADE F — LETHAL / TOXIC HAZARD',
    short: 'F',
    score: 100,
    barColor: 'from-red-500 via-rose-600 to-red-900',
    badge: 'bg-gradient-to-br from-red-600 to-rose-900 text-white border-red-400 shadow-[0_0_20px_rgba(239,68,68,0.7)] animate-pulse',
    text: 'text-red-400',
    border: 'border-red-500/60',
    bg: 'bg-red-950/45',
    desc: 'CRITICAL DANGER: Causes fatal heart failure, seizures, or severe organ poisoning. Strictly forbidden for patient care.'
  }
};

const CANON_META = {
  'CANON DEN': {
    color: 'text-emerald-300 bg-emerald-950/75 border-emerald-500/45',
    desc: 'Traditional Medicine Cat knowledge passed down from mentor to apprentice across all four Clans.'
  },
  'RARE LORE': {
    color: 'text-cyan-300 bg-cyan-950/75 border-cyan-500/45',
    desc: 'Specialized or ancient technique preserved by senior healers like Jayfeather, Leafpool, and Barkface.'
  },
  'ADVANCED / NON-CANON': {
    color: 'text-amber-300 bg-amber-950/75 border-amber-500/45',
    desc: 'Scientifically realistic veterinary preparation—effective in reality, though too methodical for standard Clan life.'
  },
  'FORBIDDEN / DARK FOREST': {
    color: 'text-red-300 bg-red-950/85 border-red-500/55',
    desc: 'Violates the Medicine Cat Code. Associated with Dark Forest plots or fatal look-alike accidents.'
  }
};

// ============================================================================
// COMPLETE WARRIOR CATS HERBARIUM, MATERIALS, TOXINS & REMEDIES (85 ITEMS)
// ============================================================================
const ITEMS = {
  // ==========================================================================
  // CLASS I: WILD CLAN HERBS & ROOTS (27 RAW BOTANICALS)
  // ==========================================================================
  marigold: {
    id: 'marigold', name: 'Marigold Petals', category: 'HERB', rarity: 'Common',
    territory: 'RiverClan Marsh & Lake Edge', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Infected Claw Wounds • Swelling • Torn Paw Pads',
    potencyNote: 'Baseline antiseptic; chewing or pressing into juice unlocks +140% more healing oil.',
    tags: ['Antiseptic', 'Wound Care'], icon: 'Sun', color: 'text-amber-400', bg: 'bg-amber-950/50', border: 'border-amber-700/50',
    summary: 'Bright orange-gold flower petals that grow low near water. Every Medicine Cat relies on marigold to stop wounds from turning septic.',
    lore: 'Realistically, marigold (Calendula) contains antibacterial resins and anti-inflammatory compounds. Whole petals only lightly touch the wound, whereas crushing them releases golden juice that coats damaged tissue.',
    warning: 'Safe for external wounds; swallowing large amounts may cause mild stomach upset.'
  },
  catmint: {
    id: 'catmint', name: 'Catmint (Catnip)', category: 'HERB', rarity: 'Rare',
    territory: 'Twolegplace Gardens', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Greencough • Whitecough • Severe Chest Congestion',
    potencyNote: 'The #1 cure for Greencough; steeping or simmering in honey boosts relief up to +360%.',
    tags: ['Greencough', 'Airways'], icon: 'Leaf', color: 'text-emerald-400', bg: 'bg-emerald-950/50', border: 'border-emerald-700/50',
    summary: 'Soft, serrated green leaves with an irresistible sweet-mint scent found in abandoned Twoleg gardens. Essential for surviving leaf-bare plagues.',
    lore: 'Contains nepetalactone and aromatic essential oils that relax tight airways, calm coughing spasms, and help feverish cats rest.',
    warning: 'Rare in the wild—must be harvested carefully so the roots regrow before frost.'
  },
  horsetail: {
    id: 'horsetail', name: 'Horsetail Stems', category: 'HERB', rarity: 'Common',
    territory: 'RiverClan Reedbeds & Marsh', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Heavy Bleeding • Deep Claw Gashes • Infected Cuts',
    potencyNote: 'Rich in natural clotting silica; chewing into pulp speeds clotting by +125%.',
    tags: ['Stops Bleeding', 'Silica'], icon: 'Leaf', color: 'text-lime-400', bg: 'bg-lime-950/50', border: 'border-lime-700/50',
    summary: 'Tall, hollow, bristly green stalks growing in wet marshes. Chewed into a poultice to halt bleeding and seal deep battle cuts.',
    lore: 'Realistically packed with natural silica and astringent tannins that tighten torn blood vessels and help blood clot rapidly.'
  },
  comfrey: {
    id: 'comfrey', name: 'Comfrey Root', category: 'HERB', rarity: 'Uncommon',
    territory: 'ThunderClan Damp Hollows', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Broken Bones • Sprained Joints • Torn Muscles',
    potencyNote: 'Raw root is too hard to absorb; pulping into mash unlocks +160% bone-knitting allantoin.',
    tags: ['Broken Bones', 'Joint Repair'], icon: 'Hexagon', color: 'text-purple-400', bg: 'bg-purple-950/50', border: 'border-purple-700/50',
    summary: 'Large-leaved plant with thick, dark roots known as "knit-bone." Used to repair fractured legs, stiff shoulders, and wrenched joints.',
    lore: 'Contains high levels of allantoin, a compound that stimulates rapid new cell growth in damaged bone, cartilage, and tendons.',
    warning: 'External use only—eating comfrey root damages the liver. Never pack inside deep open punctures.'
  },
  burdock_root: {
    id: 'burdock_root', name: 'Burdock Root', category: 'HERB', rarity: 'Common',
    territory: 'ShadowClan Pine & Carrionplace', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Infected Rat Bites • Deep Puncture Sores',
    potencyNote: 'The vital cure for rat bites; chewing into paste increases infection-fighting contact by +150%.',
    tags: ['Rat Bites', 'Draws Infection'], icon: 'Hexagon', color: 'text-stone-300', bg: 'bg-stone-800/60', border: 'border-stone-600/50',
    summary: 'Tall weed with prickly burrs and a thick brown taproot. Medicine Cats dig up the root and chew it to save warriors bitten by Carrionplace rats.',
    lore: 'Contains polyacetylenes—natural antimicrobial chemicals that destroy deep anaerobic bacteria before blood poisoning sets in.'
  },
  poppy_seeds: {
    id: 'poppy_seeds', name: 'Poppy Seeds', category: 'HERB', rarity: 'Uncommon',
    territory: 'WindClan Moor & Old Forest', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Severe Pain • Battle Shock • Sleeplessness',
    potencyNote: 'Natural painkiller; crushing or simmering into milk-of-poppy boosts relief up to +380%.',
    tags: ['Painkiller', 'Deep Sleep'], icon: 'Moon', color: 'text-indigo-300', bg: 'bg-indigo-950/50', border: 'border-indigo-700/50',
    summary: 'Tiny black seeds shaken from dried poppy seed-heads. Eaten to dull agonizing pain and put distressed or shocked cats into a healing sleep.',
    lore: 'Contains trace natural opiate alkaloids that calm overactive pain nerves and lower shock-induced heart racing.',
    warning: 'Never give to nursing queens or tiny kits; too many seeds can slow breathing dangerously.'
  },
  feverfew: {
    id: 'feverfew', name: 'Feverfew Leaves', category: 'HERB', rarity: 'Common',
    territory: 'Lake Territories & Stream Banks', grade: 'C', canonRank: 'CANON DEN',
    treats: 'High Fever • Chills • Headaches',
    potencyNote: 'Steeping in cool dew boosts fever-breaking speed by +145% over dry leaves.',
    tags: ['Breaks Fever', 'Cooling'], icon: 'Leaf', color: 'text-teal-300', bg: 'bg-teal-950/50', border: 'border-teal-700/50',
    summary: 'Small bush with tiny daisy-like flowers and sharp-scented leaves. Given to cool down cats burning up with infection or Whitecough fever.',
    lore: 'Contains parthenolide, which blocks fever-triggering signals in the brain and eases throbbing head pain.'
  },
  borage: {
    id: 'borage', name: 'Borage Leaves', category: 'HERB', rarity: 'Uncommon',
    territory: 'ThunderClan & SkyClan Gorge', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Low Milk Supply • Stubborn Fevers • Exhaustion',
    potencyNote: 'Fuzzy raw leaves irritate the tongue; steeping in dew unlocks +215% nursing & fever support.',
    tags: ['Nursing Queens', 'Fever'], icon: 'Leaf', color: 'text-blue-400', bg: 'bg-blue-950/50', border: 'border-blue-700/50',
    summary: 'Fuzzy, hairy leaves with bright blue star-shaped blossoms. Helps nursing queens produce rich milk and brings down stubborn fevers.',
    lore: 'Rich in gamma-linolenic acid (GLA), which supports healthy milk production and encourages gentle cooling sweat through paw pads.'
  },
  yarrow: {
    id: 'yarrow', name: 'Yarrow Leaves', category: 'HERB', rarity: 'Common',
    territory: 'WindClan Moor & Sunlit Clearings', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Swallowed Poison (Forces Vomiting) • Bleeding Scratches',
    potencyNote: 'Chewing into mash triggers immediate stomach expulsion before poison absorbs.',
    tags: ['Purges Poison', 'Emetic'], icon: 'Leaf', color: 'text-lime-300', bg: 'bg-lime-950/40', border: 'border-lime-700/50',
    summary: 'Feathery, bitter-tasting green leaves growing on sunny moorland. Makes a poisoned cat vomit up deadly berries or tainted crow-food.',
    lore: 'Bitter achilleine alkaloids trigger the stomach’s gag reflex rapidly, while externally the leaves help blood clot.'
  },
  juniper_berries: {
    id: 'juniper_berries', name: 'Juniper Berries', category: 'HERB', rarity: 'Uncommon',
    territory: 'WindClan & Deepsands Gorge', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Bellyache • Gas & Cramps • Labored Breathing',
    potencyNote: 'Combining with Thyme or Ragwort creates +210% synergistic shock and muscle relief.',
    tags: ['Bellyache', 'Breathing'], icon: 'Grape', color: 'text-indigo-400', bg: 'bg-indigo-950/50', border: 'border-indigo-700/50',
    summary: 'Dark purple-blue berries growing on prickly evergreen bushes. Soothes painful bellyache, gives strength, and eases tight breathing.',
    lore: 'Aromatic volatile oils relax cramped stomach muscles and help clear sluggish mucus from the lungs.'
  },
  thyme: {
    id: 'thyme', name: 'Wild Thyme', category: 'HERB', rarity: 'Common',
    territory: 'WindClan Moor & Sunny Rocks', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Battle Shock • Anxiety • Trembling',
    potencyNote: 'Calms racing hearts after ambush or trauma; pairs best with Juniper or Poppy.',
    tags: ['Calms Shock', 'Soothing'], icon: 'Leaf', color: 'text-emerald-300', bg: 'bg-emerald-950/40', border: 'border-emerald-700/50',
    summary: 'Tiny, fragrant creeping leaves found on warm sun-baked rocks. Eaten to calm panicking, trembling cats suffering from battle shock.',
    lore: 'Contains thymol, a natural calming compound that settles nervous system panic and also acts as a mild antiseptic.'
  },
  goldenrod: {
    id: 'goldenrod', name: 'Goldenrod', category: 'HERB', rarity: 'Common',
    territory: 'WindClan & Lake Meadows', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Deep Battle Wounds • Slow-Healing Scratches',
    potencyNote: 'Blending with Marigold Juice creates a +220% faster scar-free skin-repair salve.',
    tags: ['Skin Repair', 'Wounds'], icon: 'Sparkles', color: 'text-yellow-400', bg: 'bg-yellow-950/40', border: 'border-yellow-700/50',
    summary: 'Tall plumes of bright golden-yellow flowers. Chewed into a poultice to help torn skin knit back together cleanly.',
    lore: 'Rich in quercetin and saponins that encourage new skin cells to bridge across open lacerations.'
  },
  dock: {
    id: 'dock', name: 'Dock Leaves', category: 'HERB', rarity: 'Common',
    territory: 'ThunderClan & Lake Territories', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Scratched or Burnt Paw Pads • Nettle Stings',
    potencyNote: 'Softening with Morning Dew or Honey boosts paw-pad hydration by +150%.',
    tags: ['Paw Pads', 'Cooling'], icon: 'Leaf', color: 'text-green-400', bg: 'bg-green-950/40', border: 'border-green-700/50',
    summary: 'Large, cool, broad leaves growing in shady woodland. Applied to soothe sore, blistered, or frost-cracked paw pads.',
    lore: 'Cooling plant sap and tannins reduce skin inflammation and neutralize painful stinging nettle welts.'
  },
  chervil: {
    id: 'chervil', name: 'Chervil Root & Leaf', category: 'HERB', rarity: 'Common',
    territory: 'ThunderClan & Sunningrocks', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Infected Scratches • Mild Bellyache • Kitting Exhaustion',
    potencyNote: 'Pressing into juice yields a gentle, non-stinging antiseptic wash.',
    tags: ['Gentle Wash', 'Bellyache'], icon: 'Leaf', color: 'text-green-300', bg: 'bg-green-950/40', border: 'border-green-700/50',
    summary: 'Sweet-smelling fern-like plant with a small knobby root. Juice from the leaves cleans infected cuts while chewing the root eases bellyache.',
    lore: 'Contains mild aromatic oils that fight surface bacteria without irritating sensitive skin around the face or belly.'
  },
  willow_bark: {
    id: 'willow_bark', name: 'White Willow Bark', category: 'HERB', rarity: 'Uncommon',
    territory: 'RiverClan & Lake Shoreline', grade: 'D', canonRank: 'RARE LORE',
    treats: 'Aching Joints • Severe Pain • Inflammation',
    potencyNote: 'Raw bark is tough and bitter; simmering in dew unlocks +280% aspirin-grade pain relief.',
    tags: ['Joint Pain', 'Natural Aspirin'], icon: 'TreePine', color: 'text-amber-500', bg: 'bg-amber-950/40', border: 'border-amber-800/50',
    summary: 'The pale inner bark peeled from waterside willow trees. Nature’s source of aspirin-like pain relief for battered warriors and stiff elders.',
    lore: 'Contains salicin, which converts in the body into salicylic acid—reducing deep joint swelling and fever.',
    warning: 'Use sparingly; too much salicin can irritate a cat’s stomach.'
  },
  alder_bark: {
    id: 'alder_bark', name: 'Alder Bark', category: 'HERB', rarity: 'Uncommon',
    territory: 'RiverClan Marsh & Bog', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Severe Toothache • Swollen Gums',
    potencyNote: 'Chewing into soft pulp releases +140% more gum-numbing tannins.',
    tags: ['Toothache', 'Gums'], icon: 'TreePine', color: 'text-orange-400', bg: 'bg-orange-950/40', border: 'border-orange-800/50',
    summary: 'Dark, scaly bark from marshland alder trees. Held against a throbbing tooth to numb pain and calm swollen gums.',
    lore: 'Dense astringent tannins shrink inflamed gum tissue and dull exposed dental nerve endings.'
  },
  coltsfoot: {
    id: 'coltsfoot', name: 'Coltsfoot Leaves', category: 'HERB', rarity: 'Common',
    territory: 'RiverClan Stream Banks', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Kittencough • Shortness of Breath • Cracked Pads',
    potencyNote: 'Simmering with Catmint & Honey produces Grade S Greencough & Kittencough Elixir.',
    tags: ['Kittencough', 'Breathing'], icon: 'Leaf', color: 'text-emerald-300', bg: 'bg-emerald-950/40', border: 'border-emerald-700/50',
    summary: 'Heart-shaped, white-undersided leaves appearing early in Newleaf. Eases wheezing, kittencough, and cracked paw pads.',
    lore: 'Soothing plant mucilage coats raw, irritated windpipes and calms dry hacking coughs in kits and elders.'
  },
  tansy: {
    id: 'tansy', name: 'Tansy Leaves & Blossoms', category: 'HERB', rarity: 'Common',
    territory: 'ThunderClan Forest Edge', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Whitecough • Persistent Coughs • Minor Wounds',
    potencyNote: 'Simmering with Honey & Dew creates a controlled, soothing Whitecough syrup.',
    tags: ['Whitecough', 'Coughs'], icon: 'Sun', color: 'text-yellow-300', bg: 'bg-yellow-950/50', border: 'border-yellow-700/50',
    summary: 'Strong-smelling plant with round, button-like yellow flower heads. Taken in small doses to stop coughs before they worsen into Greencough.',
    lore: 'Aromatic camphor and borneol oils help clear chest congestion and fight parasites.',
    warning: 'Must only be given in small doses; never give to pregnant queens as it can harm unborn kits.'
  },
  celandine: {
    id: 'celandine', name: 'Celandine', category: 'HERB', rarity: 'Uncommon',
    territory: 'ThunderClan Damp Shade', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Damaged Eyes • Smoke Irritation • Eye Infections',
    potencyNote: 'Diluting pressed drops in Morning Dew creates a safe, non-stinging sterile eye wash.',
    tags: ['Eye Injuries', 'Vision Care'], icon: 'Eye', color: 'text-yellow-400', bg: 'bg-yellow-950/50', border: 'border-yellow-600/50',
    summary: 'Delicate yellow-flowered woodland herb whose stems hold bright golden-orange juice. Trickled into scratched or smoke-damaged eyes.',
    lore: 'Contains mild antimicrobial alkaloids (chelidonine) that soothe inflamed conjunctiva and clear eye infections.',
    warning: 'Pure sap is strong—diluting with pure dew makes it far gentler on delicate corneas.'
  },
  ragwort: {
    id: 'ragwort', name: 'Ragwort Leaves', category: 'HERB', rarity: 'Uncommon',
    territory: 'WindClan Moor & Highstones', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Aching Joints • Leaf-Bare Chills • Weakness',
    potencyNote: 'Classic canon pairing with Juniper Berries boosts physical stamina by +200%.',
    tags: ['Strength', 'Aching Joints'], icon: 'Leaf', color: 'text-lime-400', bg: 'bg-lime-950/40', border: 'border-lime-700/50',
    summary: 'Jagged-leaved moorland plant with yellow blossoms. Crushed with juniper berries to restore strength and warm stiff, aching joints.',
    lore: 'Stimulates local blood circulation to cold, cramping muscles after long leaf-bare patrols.',
    warning: 'Use externally or in tiny blended doses; excessive ingestion stresses the liver.'
  },
  chickweed: {
    id: 'chickweed', name: 'Chickweed', category: 'HERB', rarity: 'Common',
    territory: 'ThunderClan & Sunningrocks', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Whitecough • Early Greencough (Catmint Backup)',
    potencyNote: 'Steeping with Coltsfoot & Dew provides a reliable cough remedy when Catmint is scarce.',
    tags: ['Greencough Backup', 'Soothing'], icon: 'Leaf', color: 'text-green-400', bg: 'bg-green-950/40', border: 'border-green-700/50',
    summary: 'Low-growing, tender green herb with tiny white star flowers. Used as a vital backup treatment when Catmint stores run low.',
    lore: 'Rich in soothing saponins and vitamins that calm inflamed airways and support immune recovery.'
  },
  fennel: {
    id: 'fennel', name: 'Fennel Stalks', category: 'HERB', rarity: 'Uncommon',
    territory: 'WindClan Dry Hills & Gorge', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Kitting Pain • Hip & Pelvic Cramps',
    potencyNote: 'Pressing stalks into juice eases severe labor contractions during kitting.',
    tags: ['Kitting Care', 'Hip Pain'], icon: 'Leaf', color: 'text-emerald-300', bg: 'bg-emerald-950/40', border: 'border-emerald-700/50',
    summary: 'Tall, feathery-leaved stalks smelling faintly of licorice. Broken open so queens can lap the juice to ease sharp hip pain during kitting.',
    lore: 'Contains anethole, a natural antispasmodic that relaxes smooth muscle cramps without harming newborn kits.'
  },
  mallow_leaves: {
    id: 'mallow_leaves', name: 'Mallow Leaves', category: 'HERB', rarity: 'Common',
    territory: 'RiverClan Shore & Marsh', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Severe Bellyache • Raw Sore Throat',
    potencyNote: 'Steeping with Watermint & Dew creates a velvet-smooth gastric soothing tea.',
    tags: ['Bellyache', 'Sore Throat'], icon: 'Heart', color: 'text-pink-300', bg: 'bg-pink-950/40', border: 'border-pink-700/50',
    summary: 'Soft, velvety round leaves growing near riverbanks. Soothes painful stomachaches and coats raw, inflamed throats.',
    lore: 'Packed with gentle plant mucilage that forms a protective, soothing gel over irritated stomach linings.'
  },
  sorrel: {
    id: 'sorrel', name: 'Sorrel Leaves', category: 'HERB', rarity: 'Common',
    territory: 'ThunderClan & WindClan Border', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Loss of Appetite • Post-Illness Weakness',
    potencyNote: 'Combining with Borage & Honey creates a Grade S recovery paste for weak queens.',
    tags: ['Appetite', 'Strength'], icon: 'Leaf', color: 'text-lime-300', bg: 'bg-lime-950/40', border: 'border-lime-700/50',
    summary: 'Tangy, arrow-shaped leaves that wake up a sick cat’s appetite and restore energy after long bouts of Greencough.',
    lore: 'High in Vitamin C and organic acids that stimulate digestion and help weakened warriors keep prey down.'
  },
  lavender: {
    id: 'lavender', name: 'Lavender Blossoms', category: 'HERB', rarity: 'Uncommon',
    territory: 'Twolegplace & WindClan Edge', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Fever & Chills • Panic • Scent Masking',
    potencyNote: 'Steeping with Feverfew & Dew calms fever delirium and racing hearts simultaneously.',
    tags: ['Fever & Chills', 'Calming'], icon: 'Sparkles', color: 'text-purple-300', bg: 'bg-purple-950/50', border: 'border-purple-700/50',
    summary: 'Fragrant purple flower spikes found near Twoleg fences. Cools fevers, eases chills, and calms panicking cats.',
    lore: 'Linalool calms central nervous system agitation while gently lowering fever tension.'
  },
  blackberry_leaves: {
    id: 'blackberry_leaves', name: 'Blackberry Leaves', category: 'HERB', rarity: 'Common',
    territory: 'ThunderClan & ShadowClan Brambles', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Bee & Wasp Stings • Swollen Welts',
    potencyNote: 'Chewing into pulp draws out sting venom and reduces swelling fast.',
    tags: ['Bee Stings', 'Swelling'], icon: 'Leaf', color: 'text-emerald-400', bg: 'bg-emerald-950/40', border: 'border-emerald-700/50',
    summary: 'Toothed green leaves plucked carefully from thorny bramble thickets. Chewed into a poultice to ease painful bee and wasp stings.',
    lore: 'Astringent tannins constrict blood vessels around the sting site, stopping insect venom from spreading.'
  },
  watermint: {
    id: 'watermint', name: 'Watermint', category: 'HERB', rarity: 'Common',
    territory: 'RiverClan Streams & Lake Edge', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Severe Bellyache • Cramps & Nausea',
    potencyNote: 'Steeping with Mallow Leaves & Dew relieves severe digestive spasms.',
    tags: ['Bellyache', 'Cooling'], icon: 'Leaf', color: 'text-teal-400', bg: 'bg-teal-950/40', border: 'border-teal-700/50',
    summary: 'Lush, refreshing green herb growing right at the water’s edge. The classic RiverClan cure for severe bellyache.',
    lore: 'Natural menthol relaxes smooth muscle cramps in the stomach and intestines.'
  },

  // ==========================================================================
  // CLASS II: NATURAL CARRIERS, BINDINGS & TOOLS (8 ITEMS)
  // ==========================================================================
  cobwebs: {
    id: 'cobwebs', name: 'Clean Cobwebs', category: 'BASE', rarity: 'Common',
    territory: 'All Clan Dens & Hollows', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Active Bleeding • Dressing Binding • Splint Wrapping',
    potencyNote: 'Dry webs stick to scabs; soaking in Marigold Juice upgrades them to Grade A/S dressings!',
    tags: ['Stops Bleeding', 'Bandage'], icon: 'Network', color: 'text-slate-200', bg: 'bg-slate-800/70', border: 'border-slate-500/50',
    summary: 'Silky white spider webs gathered from dry hollows and bushes. Pressed onto wounds to soak up blood and bind herbal poultices in place.',
    lore: 'Realistically rich in Vitamin K and natural antimicrobial proteins; forms a stretchy fibrous mesh that traps clotting blood cells.'
  },
  honey: {
    id: 'honey', name: 'Wild Honeycomb', category: 'BASE', rarity: 'Rare',
    territory: 'ThunderClan & SkyClan Gorge', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Smoke-Damaged Throats • Coughs • Infected Wounds',
    potencyNote: 'Supercharges herbal salves & elixirs by pulling bacteria out via osmotic pressure.',
    tags: ['Sore Throat', 'Antibacterial'], icon: 'Hexagon', color: 'text-amber-300', bg: 'bg-amber-900/50', border: 'border-amber-500/50',
    summary: 'Golden, sweet wild honey harvested from hollow trees. Soothes raw, smoke-burnt throats and makes bitter herbs easy to swallow.',
    lore: 'Naturally releases trace hydrogen peroxide and draws moisture out of bacteria so germs cannot survive.'
  },
  morning_dew: {
    id: 'morning_dew', name: 'Pure Morning Dew', category: 'BASE', rarity: 'Common',
    territory: 'Highstones / Moonpool & Meadows', grade: 'D', canonRank: 'CANON DEN',
    treats: 'Dehydration • Herbal Steeping • Eye & Wound Flushing',
    potencyNote: 'Clean, parasite-free liquid solvent needed to brew all steeped draughts and washes.',
    tags: ['Pure Water', 'Steeping Base'], icon: 'Droplets', color: 'text-cyan-300', bg: 'bg-cyan-950/50', border: 'border-cyan-700/50',
    summary: 'Crystal-clear water droplets collected from broad leaves at dawn. Safe for feverish cats to lap and pure enough to brew herbal infusions.',
    lore: 'Unlike stagnant marsh puddles, morning dew is free of liver flukes and runoff bacteria.'
  },
  oak_moss: {
    id: 'oak_moss', name: 'Soft Oak Moss', category: 'BASE', rarity: 'Common',
    territory: 'Old Forest & ThunderClan Woods', grade: 'D', canonRank: 'CANON DEN',
    treats: 'Water Transport • Wound Cushioning • Splint Padding',
    potencyNote: 'Holds 15x its weight in soothing herbal liquids or mouse bile.',
    tags: ['Absorbent Pad', 'Cushion'], icon: 'Leaf', color: 'text-emerald-500', bg: 'bg-emerald-950/40', border: 'border-emerald-800/50',
    summary: 'Thick, spongy forest moss used to carry water to trapped cats, cushion broken bones, and hold liquid remedies.',
    lore: 'Natural sponge-like cells absorb fluids without dripping, while mild lichen acids resist rot.'
  },
  pine_resin: {
    id: 'pine_resin', name: 'Conifer Pitch', category: 'BASE', rarity: 'Uncommon',
    territory: 'ShadowClan Pine Forest', grade: 'D', canonRank: 'RARE LORE',
    treats: 'Waterproofing Bandages • Sealing Limb Casts',
    potencyNote: 'Forms an impenetrable waterproof shell over Marigold-soaked cobwebs.',
    tags: ['Waterproof Seal', 'Tree Sap'], icon: 'Droplet', color: 'text-amber-500', bg: 'bg-amber-950/50', border: 'border-amber-700/50',
    summary: 'Thick, sticky golden sap oozing from ShadowClan pine trunks. Seals bandages against swamp water, mud, and melting snow.',
    lore: 'Volatile pine terpenes repel water and keep marsh bacteria out of healing limb injuries.'
  },
  mouse_bile: {
    id: 'mouse_bile', name: 'Mouse Bile', category: 'BASE', rarity: 'Uncommon',
    territory: 'Medicine Den Store (All Clans)', grade: 'C', canonRank: 'CANON DEN',
    treats: 'Stubborn Ticks on Elders & Warriors',
    potencyNote: 'Soaking into Oak Moss creates a clean applicator pad that protects your tongue.',
    tags: ['Removes Ticks', 'Foul-Smelling'], icon: 'FlaskConical', color: 'text-lime-500', bg: 'bg-lime-950/50', border: 'border-lime-800/50',
    summary: 'Foul-smelling greenish liquid collected from mice and stored in moss. One dab makes engorged ticks drop right off.',
    lore: 'Bile salts irritate tick mouthparts so they let go completely without leaving infected heads under the skin.'
  },
  ash_charcoal: {
    id: 'ash_charcoal', name: 'Cold Campfire Charcoal', category: 'BASE', rarity: 'Uncommon',
    territory: 'Twolegplace / Lightning-Struck Tree', grade: 'D', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Swallowed Toxins • Tainted Crow-Food Poisoning',
    potencyNote: 'Steeping in Morning Dew creates Grade S Activated Charcoal Slurry to trap gut poisons.',
    tags: ['Binds Poisons', 'Carbon'], icon: 'Hexagon', color: 'text-stone-300', bg: 'bg-stone-900/80', border: 'border-stone-500/50',
    summary: 'Clean, cooled black wood charcoal left from a lightning-struck tree or cold Twoleg firepit. Acts like a sponge for poisons in the stomach.',
    lore: 'Realistically, porous wood carbon traps toxic plant alkaloids in its microscopic pores so they pass safely out of the body instead of entering the blood.'
  },
  clean_sticks: {
    id: 'clean_sticks', name: 'Straight Hazel Twigs', category: 'BASE', rarity: 'Common',
    territory: 'ThunderClan & SkyClan Undergrowth', grade: 'D', canonRank: 'RARE LORE',
    treats: 'Rigid Splint Support for Broken Legs',
    potencyNote: 'Binding with Comfrey Mash & Cobwebs creates a Grade S Rigid Fracture Splint.',
    tags: ['Splint Frame', 'Bone Support'], icon: 'Hammer', color: 'text-amber-600', bg: 'bg-amber-950/40', border: 'border-amber-800/50',
    summary: 'Smooth, straight hazel twigs stripped of rough bark. Bound alongside broken limbs to keep shattered bones straight while comfrey heals them.',
    lore: 'Prevents jagged bone ends from tearing surrounding muscle while new bone callus forms.'
  },

  // ==========================================================================
  // CLASS III: LETHAL & FORBIDDEN FLORA (5 RAW HAZARDS)
  // ==========================================================================
  deathberries: {
    id: 'deathberries', name: 'Deathberries (Yew)', category: 'TOXIN', rarity: 'Rare',
    territory: 'ShadowClan & Ravine Shadows', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — LETHAL HEART-STOPPING POISON',
    potencyNote: 'FATAL (Grade F): A single berry stops a cat’s heart within heartbeats.',
    tags: ['Lethal Poison', 'Heart Failure'], icon: 'Skull', color: 'text-red-500', bg: 'bg-red-950/65', border: 'border-red-600/65',
    summary: 'Bright red berries growing on dark evergreen yew bushes. Even one berry is fatal to kits, warriors, and elders.',
    lore: 'Contains cardiotoxic taxine alkaloids that paralyze heart muscle contractions almost immediately.',
    warning: 'DEADLY HAZARD: Destroy away from camp or store in sealed, inaccessible crevices.'
  },
  foxglove_seeds: {
    id: 'foxglove_seeds', name: 'Foxglove Seeds', category: 'TOXIN', rarity: 'Rare',
    territory: 'Twolegplace & Forest Edge', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — LETHAL HEART ARRHYTHMIA TOXIN',
    potencyNote: 'FATAL (Grade F): Easily mistaken for Poppy Seeds; causes fatal heart failure.',
    tags: ['Poppy Look-Alike', 'Lethal'], icon: 'Skull', color: 'text-rose-400', bg: 'bg-rose-950/65', border: 'border-rose-600/65',
    summary: 'Tiny dark seeds from tall purple bell-flowers. Deceptively identical in size and color to harmless poppy seeds.',
    lore: 'Contains digitalis cardiac glycosides that send the heart into violent, fatal irregular rhythms.',
    warning: 'CRITICAL LOOK-ALIKE HAZARD: Never store near Poppy Seeds!'
  },
  water_hemlock: {
    id: 'water_hemlock', name: 'Water Hemlock', category: 'TOXIN', rarity: 'Rare',
    territory: 'RiverClan Marsh & Creek Banks', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — LETHAL SEIZURE NEUROTOXIN',
    potencyNote: 'FATAL (Grade F): Triggers violent convulsions and stops breathing.',
    tags: ['Neurotoxin', 'Seizures'], icon: 'Skull', color: 'text-purple-400', bg: 'bg-purple-950/65', border: 'border-purple-600/65',
    summary: 'White-flowered marsh plant with hollow stems and purple-streaked roots. Often mistaken for harmless wild chervil or parsley.',
    lore: 'Cicutoxin overloads brain nerve receptors, causing sudden, fatal seizures and respiratory paralysis.',
    warning: 'Deadly even in tiny chewed amounts.'
  },
  nightshade: {
    id: 'nightshade', name: 'Deadly Nightshade', category: 'TOXIN', rarity: 'Rare',
    territory: 'ShadowClan Bog & Old Ruins', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — LETHAL DELIRIANT & COMA TOXIN',
    potencyNote: 'FATAL (Grade F): Shiny black berries cause blindness, delirium, and coma.',
    tags: ['Deliriant', 'Lethal'], icon: 'Skull', color: 'text-fuchsia-400', bg: 'bg-fuchsia-950/65', border: 'border-fuchsia-600/65',
    summary: 'Glossy black berries hanging beneath purple bell-shaped blossoms in dark, damp ruins.',
    lore: 'Atropine and scopolamine block vital nerve signals, causing extreme fever, dilated pupils, and organ failure.',
    warning: 'Forbidden Dark Forest poison.'
  },
  holly_berries: {
    id: 'holly_berries', name: 'Holly Berries', category: 'TOXIN', rarity: 'Common',
    territory: 'ThunderClan Deep Woods', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — TOXIC BERRIES (SEVERE VOMITING & COLLAPSE)',
    potencyNote: 'TOXIC (Grade F): Less instantly fatal than yew, but causes violent poisoning in kits.',
    tags: ['Toxic Berry', 'Organ Stress'], icon: 'Skull', color: 'text-red-400', bg: 'bg-red-950/55', border: 'border-red-700/60',
    summary: 'Bright red winter berries growing among prickly glossy green leaves. Often tempts curious kits during leaf-bare.',
    lore: 'Contains ilicin and saponins that cause severe stomach inflammation, dehydration, and collapse.',
    warning: 'Keep kits away from holly bushes during leaf-bare.'
  },

  // ==========================================================================
  // CLASS IV: EXPRESSED JUICES & MASTICATED PULPS (14 PREPARATIONS)
  // ==========================================================================
  marigold_juice: {
    id: 'marigold_juice', name: 'Expressed Marigold Juice', category: 'JUICE', rarity: 'Common',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Infected Wounds • Torn Ears • Soaking Cobwebs',
    potencyNote: '+140% stronger antimicrobial coverage than pressing whole petals onto fur.',
    tags: ['Antiseptic Juice', 'Soaking Base'], icon: 'Droplet', color: 'text-amber-300', bg: 'bg-amber-900/60', border: 'border-amber-500/50',
    summary: 'Warm golden-orange liquid squeezed from chewed marigold petals. Flows deep into ragged claw tears and saturates cobwebs evenly.',
    lore: 'Crushing the petals ruptures microscopic oil glands, freeing concentrated antimicrobial calendula resins.'
  },
  horsetail_pulp: {
    id: 'horsetail_pulp', name: 'Masticated Horsetail Pulp', category: 'JUICE', rarity: 'Common',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Bleeding Battle Gashes • Torn Flanks',
    potencyNote: '+125% faster blood clotting than laying raw stems over a wound.',
    tags: ['Clotting Paste', 'Triage'], icon: 'Leaf', color: 'text-lime-300', bg: 'bg-lime-900/60', border: 'border-lime-500/50',
    summary: 'Crushed, fibrous green paste chewed from horsetail stalks. Packs directly into bleeding gashes to seal ruptured blood vessels.',
    lore: 'Exposes dissolved silica and astringent tannins directly to torn capillaries for rapid clot formation.'
  },
  burdock_paste: {
    id: 'burdock_paste', name: 'Burdock Root Paste', category: 'JUICE', rarity: 'Common',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Rat Bites • Swollen Puncture Sores',
    potencyNote: '+150% faster neutralization of rat-bite bacteria than chewing raw root.',
    tags: ['Rat-Bite Cure', 'Anti-Sepsis'], icon: 'Hexagon', color: 'text-stone-200', bg: 'bg-stone-800/80', border: 'border-stone-500/50',
    summary: 'Thick, earthy root poultice chewed smooth to pack over nasty rat bites.',
    lore: 'Pulping the taproot releases polyacetylene compounds that halt anaerobic infection before fever spikes.'
  },
  comfrey_mash: {
    id: 'comfrey_mash', name: 'Comfrey Root Mash', category: 'JUICE', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Sprained Legs • Cracked Ribs • Stiff Joints',
    potencyNote: '+160% better skin absorption of bone-healing allantoin.',
    tags: ['Joint & Bone', 'Allantoin'], icon: 'Hexagon', color: 'text-purple-300', bg: 'bg-purple-900/60', border: 'border-purple-500/50',
    summary: 'Slick, soothing root paste plastered onto bruised shoulders, twisted ankles, and fractured limbs.',
    lore: 'Natural root mucilage holds cell-regenerating allantoin snug against the skin beneath the fur.'
  },
  poppy_paste: {
    id: 'poppy_paste', name: 'Crushed Poppy Paste', category: 'JUICE', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Acute Trauma Pain • Restlessness • Shock',
    potencyNote: '+130% faster calming and pain relief than swallowing whole seeds.',
    tags: ['Fast Pain Relief', 'Sedative'], icon: 'Moon', color: 'text-indigo-200', bg: 'bg-indigo-900/60', border: 'border-indigo-500/50',
    summary: 'Crushed seed paste lapped from a leaf to calm screaming pain and help injured warriors sleep.',
    lore: 'Breaking the hard seed shells allows immediate absorption of soothing natural alkaloids.'
  },
  yarrow_mash: {
    id: 'yarrow_mash', name: 'Yarrow Emetic Mash', category: 'JUICE', rarity: 'Common',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Emergency Purge of Swallowed Poisons',
    potencyNote: 'Forces stomach emptying within heartbeats before poison reaches the blood.',
    tags: ['Poison Purge', 'Emetic'], icon: 'Leaf', color: 'text-lime-200', bg: 'bg-lime-900/50', border: 'border-lime-500/50',
    summary: 'Bitter green leaf mash fed immediately when a cat accidentally eats deathberries or tainted prey.',
    lore: 'Rapidly triggers vomiting to expel stomach contents before toxins pass into the bloodstream.'
  },
  chervil_juice: {
    id: 'chervil_juice', name: 'Chervil Antiseptic Juice', category: 'JUICE', rarity: 'Common',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Facial Scratches • Sensitive Wounds • Mild Bellyache',
    potencyNote: 'Gentle, non-stinging herbal cleanser ideal for kits and sensitive areas.',
    tags: ['Gentle Cleanser', 'Soothing'], icon: 'Droplet', color: 'text-green-200', bg: 'bg-green-900/60', border: 'border-green-500/50',
    summary: 'Sweet, mild green juice pressed from chervil leaves. Cleans delicate scratches near eyes or whiskers without stinging.',
    lore: 'Mild aromatic compounds discourage bacterial growth while keeping delicate tissue calm.'
  },
  alder_pulp: {
    id: 'alder_pulp', name: 'Chewed Alder Bark Pulp', category: 'JUICE', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Throbbing Toothache • Inflamed Gums',
    potencyNote: '+140% stronger local gum numbing via concentrated bark tannins.',
    tags: ['Toothache', 'Astringent'], icon: 'TreePine', color: 'text-orange-300', bg: 'bg-orange-900/60', border: 'border-orange-500/50',
    summary: 'Softened inner alder bark packed directly around a sore tooth or swollen gumline.',
    lore: 'Concentrated tannins constrict swollen gum capillaries and dull exposed dental nerves.'
  },
  celandine_drops: {
    id: 'celandine_drops', name: 'Expressed Celandine Drops', category: 'JUICE', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Scratched Eyes • Smoke-Irritated Eyes',
    potencyNote: 'Pure golden sap for eye injuries; steeping in Morning Dew upgrades to Grade S!',
    tags: ['Eye Drops', 'Vision'], icon: 'Eye', color: 'text-yellow-300', bg: 'bg-yellow-900/60', border: 'border-yellow-500/50',
    summary: 'Bright yellow-orange drops squeezed from celandine stems directly into injured or smoky eyes.',
    lore: 'Relieves painful eye inflammation and fights infection after fire smoke or claw grazes.'
  },
  blackberry_sting_pulp: {
    id: 'blackberry_sting_pulp', name: 'Blackberry Sting Poultice', category: 'JUICE', rarity: 'Common',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Bee Stings • Wasp Stings • Swollen Paws',
    potencyNote: '+135% faster swelling reduction than pressing whole leaves on fur.',
    tags: ['Sting Relief', 'Anti-Swelling'], icon: 'Leaf', color: 'text-emerald-300', bg: 'bg-emerald-900/60', border: 'border-emerald-500/50',
    summary: 'Crushed bramble-leaf paste pressed over hot, throbbing bee or wasp stings.',
    lore: 'Releases astringent tannins that shrink swollen blood vessels and draw out sting irritation.'
  },
  fennel_juice: {
    id: 'fennel_juice', name: 'Expressed Fennel Juice', category: 'JUICE', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Kitting Contractions • Sharp Hip Pain',
    potencyNote: 'Fast-acting liquid relief for queens during difficult kitting.',
    tags: ['Kitting Relief', 'Antispasmodic'], icon: 'Droplet', color: 'text-emerald-200', bg: 'bg-emerald-900/60', border: 'border-emerald-500/50',
    summary: 'Sweet, licorice-scented juice squeezed from broken fennel stalks for queens in labor.',
    lore: 'Relaxes painful uterine and hip muscle spasms safely without sedating newborn kits.'
  },
  bellyache_mix: {
    id: 'bellyache_mix', name: 'Juniper-Thyme Calming Mash', category: 'JUICE', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'CANON DEN',
    treats: 'Bellyache + Post-Battle Shock Simultaneously',
    potencyNote: '+210% dual-action relief calming both a racing heart and a cramped stomach.',
    tags: ['Canon Synergy', 'Shock & Gut'], icon: 'Sparkles', color: 'text-emerald-200', bg: 'bg-emerald-900/60', border: 'border-emerald-400/50',
    summary: 'Classic Medicine Cat two-herb mash combining crushed Juniper berries with soothing Wild Thyme.',
    lore: 'Thyme calms adrenaline panic while juniper oils relax painful digestive spasms.'
  },
  ragwort_juniper_mash: {
    id: 'ragwort_juniper_mash', name: 'Ragwort-Juniper Strength Mash', category: 'JUICE', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'CANON DEN',
    treats: 'Aching Joints • Leaf-Bare Chills • Exhaustion',
    potencyNote: '+200% boost to circulation, joint warmth, and physical stamina.',
    tags: ['Canon Synergy', 'Stamina & Joints'], icon: 'Sparkles', color: 'text-lime-200', bg: 'bg-lime-900/60', border: 'border-lime-400/50',
    summary: 'Famous WindClan blend of crushed Ragwort leaves and Juniper berries that restores strength and warms stiff joints.',
    lore: 'Boosts peripheral blood flow to cold, aching muscles while juniper eases chest tightness.'
  },

  // ==========================================================================
  // CLASS V: STEEPED DRAUGHTS & CONCENTRATED ELIXIRS (20 PREPARATIONS)
  // ==========================================================================
  marigold_cobwebs: {
    id: 'marigold_cobwebs', name: 'Marigold-Soaked Cobwebs', category: 'BASE', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'RARE LORE',
    treats: 'Infected Wounds • Non-Stick Wound Packing',
    potencyNote: '+240% antimicrobial action; prevents dry cobwebs from sticking to raw flesh. Sun-cure for Grade S!',
    tags: ['Antiseptic Silk', 'Wet Compress'], icon: 'Network', color: 'text-amber-300', bg: 'bg-amber-900/60', border: 'border-amber-400/50',
    summary: 'Clean spider silk steeped thoroughly in golden marigold juice. Forms a moist, germ-killing compress that won’t tear fresh scabs.',
    lore: 'Spider silk proteins absorb calendula resins like a wick. Tip: Sun-curing this creates shelf-stable Grade S Marigold Gauze!'
  },
  sterile_ocular_wash: {
    id: 'sterile_ocular_wash', name: 'Dew-Diluted Celandine Eye Wash', category: 'DRAUGHT', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Smoke-Burned Eyes • Scratched Corneas • Eye Infections',
    potencyNote: '+330% safer & more soothing than raw sap; flushes ash and germs without stinging.',
    tags: ['Masterwork', 'Eye-Saving Wash'], icon: 'Eye', color: 'text-cyan-200', bg: 'bg-cyan-900/75', border: 'border-amber-400/60',
    summary: 'Celandine drops gently diluted in pure morning dew to create a soothing, sterile ophthalmic rinse.',
    lore: 'Realistically, pure plant sap can sting delicate eye membranes; diluting in clean dew preserves antimicrobial action while gently flushing smoke grit.'
  },
  catmint_infusion: {
    id: 'catmint_infusion', name: 'Dew-Steeped Catmint Draught', category: 'DRAUGHT', rarity: 'Rare',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'CANON DEN',
    treats: 'Greencough • High Fever & Dehydration',
    potencyNote: '+200% airway opening & hydration compared to chewing dry catmint leaves.',
    tags: ['Greencough Cure', 'Hydrating'], icon: 'Coffee', color: 'text-emerald-300', bg: 'bg-emerald-900/70', border: 'border-emerald-400/50',
    summary: 'Fragrant green herbal water steeped from catmint leaves in pure morning dew.',
    lore: 'Extracts soothing bronchodilator oils while rehydrating feverish patients too weak to chew.'
  },
  honeyed_catmint_syrup: {
    id: 'honeyed_catmint_syrup', name: 'Honey-Simmered Catmint Syrup', category: 'DRAUGHT', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Severe Greencough • Raw, Bleeding Cough Throats',
    potencyNote: '+340% cough suppression; honey coats inflamed airways while catmint opens lungs.',
    tags: ['Masterwork', 'Greencough S-Tier'], icon: 'Sparkles', color: 'text-amber-300', bg: 'bg-emerald-900/80', border: 'border-amber-400/60',
    summary: 'Warm, golden-green reduction of Catmint leaves simmered with Wild Honey and Morning Dew.',
    lore: 'Realistically, honey forms a protective demulcent barrier over raw throat tissue while nepetalactone relaxes tight bronchial tubes.'
  },
  greencough_elixir: {
    id: 'greencough_elixir', name: 'Dual-Leaf Greencough Elixir', category: 'DRAUGHT', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Critical Leaf-Bare Greencough & Kittencough',
    potencyNote: '+375% respiratory rescue—combines Catmint bronchodilation + Coltsfoot mucilage + Honey!',
    tags: ['Masterwork', 'Ultimate Lung Cure'], icon: 'Sparkles', color: 'text-amber-200', bg: 'bg-emerald-950/90', border: 'border-amber-300/70',
    summary: 'The pinnacle respiratory syrup: Catmint and Coltsfoot simmered into Wild Honey.',
    lore: 'Catmint opens constricted airways, Coltsfoot thins stubborn chest mucus, and Honey soothes coughing spasms.'
  },
  whitecough_tea: {
    id: 'whitecough_tea', name: 'Chickweed-Coltsfoot Cough Tea', category: 'DRAUGHT', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'RARE LORE',
    treats: 'Whitecough • Wheezing • Saves Rare Catmint Stores',
    potencyNote: '+225% effective against early chest colds without spending precious Catmint.',
    tags: ['Whitecough', 'Smart Triage'], icon: 'Coffee', color: 'text-emerald-300', bg: 'bg-emerald-900/65', border: 'border-emerald-400/50',
    summary: 'Soothing dew infusion of Chickweed and Coltsfoot leaves designed to stop Whitecough before it turns deadly.',
    lore: 'Combines chickweed saponins with coltsfoot mucilage to clear mild congestion early in leaf-bare.'
  },
  tansy_cough_syrup: {
    id: 'tansy_cough_syrup', name: 'Honeyed Tansy Cough Syrup', category: 'DRAUGHT', rarity: 'Uncommon',
    territory: 'Advanced Apothecary', grade: 'A', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Hacking Whitecough • Throat Tickle',
    potencyNote: '+215% smoother and safer dosing than chewing bitter raw tansy leaves.',
    tags: ['Whitecough', 'Measured Dose'], icon: 'Coffee', color: 'text-yellow-300', bg: 'bg-yellow-900/65', border: 'border-yellow-400/50',
    summary: 'Sweetened dew decoction of Tansy and Wild Honey that calms persistent coughing fits.',
    lore: 'Honey masks tansy’s sharp bitterness and ensures controlled, small-dose relief.',
    warning: 'Never administer to pregnant queens.'
  },
  feverfew_draught: {
    id: 'feverfew_draught', name: 'Chilled Feverfew Draught', category: 'DRAUGHT', rarity: 'Common',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'High Fever • Overheating • Head Pain',
    potencyNote: '+145% faster systemic fever reduction than dry leaves.',
    tags: ['Breaks Fever', 'Cooling'], icon: 'Droplets', color: 'text-teal-200', bg: 'bg-teal-900/60', border: 'border-teal-400/50',
    summary: 'Cool herbal infusion brewed from feverfew leaves in fresh morning dew.',
    lore: 'Rapidly absorbed by the stomach to lower dangerous body temperatures.'
  },
  dual_fever_breaker: {
    id: 'dual_fever_breaker', name: 'Feverfew-Borage Crisis Draught', category: 'DRAUGHT', rarity: 'Rare',
    territory: 'Medicine Den Masterwork', grade: 'S', canonRank: 'RARE LORE',
    treats: 'Life-Threatening Sepsis or Greencough Fevers',
    potencyNote: '+345% rapid temperature drop via dual brain-cooling & paw-pad heat release.',
    tags: ['Masterwork', 'Critical Fever'], icon: 'Sparkles', color: 'text-cyan-200', bg: 'bg-blue-950/85', border: 'border-amber-400/60',
    summary: 'Potent dual-herb infusion combining Feverfew and Borage in pure morning dew.',
    lore: 'Feverfew resets the brain’s fever thermostat while Borage promotes cooling heat dissipation through the paw pads.'
  },
  starclan_fever_calmer: {
    id: 'starclan_fever_calmer', name: 'Lavender-Feverfew Rest Draught', category: 'DRAUGHT', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'RARE LORE',
    treats: 'Fever Delirium • Chills • Nightmares & Panic',
    potencyNote: '+230% relief for feverish patients suffering from restlessness and chills.',
    tags: ['Fever & Calm', 'Restorative'], icon: 'Moon', color: 'text-purple-200', bg: 'bg-purple-900/65', border: 'border-purple-400/50',
    summary: 'Fragrant infusion of Lavender blossoms and Feverfew leaves in morning dew.',
    lore: 'Cools burning fevers while calming delirium so exhausted warriors finally sleep.'
  },
  borage_tonic: {
    id: 'borage_tonic', name: 'Borage & Dew Nursing Tonic', category: 'DRAUGHT', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'CANON DEN',
    treats: 'Nursing Queens • Low Milk • Post-Kitting Fever',
    potencyNote: '+215% boost to milk flow and hydration without prickly leaf irritation.',
    tags: ['Queen Care', 'Milk Supply'], icon: 'Heart', color: 'text-blue-300', bg: 'bg-blue-900/60', border: 'border-blue-400/50',
    summary: 'Smooth, blue-tinted herbal drink steeped from borage leaves in morning dew.',
    lore: 'Delivers essential fatty acids and hydration gently to exhausted nursing queens.'
  },
  gastric_soothing_tea: {
    id: 'gastric_soothing_tea', name: 'Watermint-Mallow Belly Tonic', category: 'DRAUGHT', rarity: 'Uncommon',
    territory: 'RiverClan / Medicine Den', grade: 'A', canonRank: 'RARE LORE',
    treats: 'Severe Bellyache • Cramps • Acidic Stomach Irritation',
    potencyNote: '+245% faster stomach relief—coats gut lining while stopping muscle spasms.',
    tags: ['Bellyache A-Tier', 'Soothing'], icon: 'Coffee', color: 'text-teal-200', bg: 'bg-teal-900/70', border: 'border-teal-400/50',
    summary: 'Velvety herbal infusion blending cooling Watermint and soothing Mallow leaves.',
    lore: 'Mallow mucilage coats raw stomach walls while watermint menthol stops painful intestinal cramps.'
  },
  activated_charcoal_slurry: {
    id: 'activated_charcoal_slurry', name: 'Activated Charcoal Toxin Slurry', category: 'DRAUGHT', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Swallowed Berries • Crow-Food Poisoning • Post-Yarrow Purge',
    potencyNote: '+350% toxin binding—traps remaining poisons in the gut before they enter the blood!',
    tags: ['Masterwork', 'Universal Antidote'], icon: 'FlaskConical', color: 'text-slate-200', bg: 'bg-stone-900/90', border: 'border-amber-400/60',
    summary: 'Fine campfire charcoal suspended in pure morning dew. Acts as a molecular sponge inside the stomach to trap deadly poisons.',
    lore: 'Realistically the gold standard in veterinary toxicology: porous carbon binds plant alkaloids so they pass harmlessly out of the body.'
  },
  salicin_decoction: {
    id: 'salicin_decoction', name: 'Simmered Willow Salicin Brew', category: 'DRAUGHT', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'A', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Deep Joint Pain • Battle Bruising • Persistent Inflammation',
    potencyNote: '+280% stronger pain and swelling relief than chewing raw willow bark.',
    tags: ['Clinical Painkiller', 'Salicin'], icon: 'Flame', color: 'text-amber-300', bg: 'bg-amber-900/70', border: 'border-amber-400/50',
    summary: 'Rich amber liquid simmered from white willow bark to extract natural aspirin-grade salicin.',
    lore: 'Heat breaks down tough bark fibers, releasing dissolved salicin that eases deep musculoskeletal pain.'
  },
  elder_joint_elixir: {
    id: 'elder_joint_elixir', name: 'Elder’s Leaf-Bare Joint Elixir', category: 'DRAUGHT', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Severe Elder Arthritis • Leaf-Bare Stiffness & Chills',
    potencyNote: '+355% mobility restoration—combines Willow Salicin + Ragwort Circulation + Juniper!',
    tags: ['Masterwork', 'Elder Care'], icon: 'Sparkles', color: 'text-amber-200', bg: 'bg-amber-950/85', border: 'border-amber-400/65',
    summary: 'Warming medicinal brew combining Ragwort-Juniper mash with White Willow bark.',
    lore: 'Relieves deep joint inflammation with salicin while boosting warm blood flow to stiff leaf-bare limbs.'
  },
  milk_of_poppy: {
    id: 'milk_of_poppy', name: 'Concentrated Milk-of-Poppy', category: 'DRAUGHT', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Shattered Bones • Severe Trauma • Deep Anesthesia',
    potencyNote: '+380% surgical-grade pain suppression; lets Medicine Cats set broken bones without shock.',
    tags: ['Masterwork', 'Deep Anesthesia'], icon: 'Moon', color: 'text-indigo-200', bg: 'bg-indigo-950/85', border: 'border-amber-400/60',
    summary: 'Sweetened, simmered reduction of Poppy Seeds, Wild Honey, and Morning Dew.',
    lore: 'Extracts maximum soothing alkaloids into a measured honey elixir so gravely wounded cats sleep pain-free.',
    warning: 'Administer strictly by measured drops; never give to kits.'
  },

  // ==========================================================================
  // CLASS VI: SALVES, DRESSINGS & SPLINTS (18 PREPARATIONS)
  // ==========================================================================
  sterile_marigold_gauze: {
    id: 'sterile_marigold_gauze', name: 'Sun-Cured Marigold Gauze', category: 'DRESSING', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Severe Infected Wounds • Field Patrol First-Aid',
    potencyNote: '+350% wound sterility & zero scab-ripping when changing bandages!',
    tags: ['Masterwork Gauze', 'Non-Stick'], icon: 'ShieldPlus', color: 'text-amber-300', bg: 'bg-amber-900/75', border: 'border-amber-400/70',
    summary: 'Cobwebs soaked in Marigold Juice and sun-cured into dry, sterile, non-stick antiseptic gauze.',
    lore: 'Realistically, saturating spider silk in calendula juice and drying it locks antibacterial resins into the fibers—preventing rot and stopping dry webs from tearing fragile new skin when removed.'
  },
  antiseptic_moss_wrap: {
    id: 'antiseptic_moss_wrap', name: 'Marigold-Moss Trauma Bandage', category: 'DRESSING', rarity: 'Rare',
    territory: 'Medicine Den Masterwork', grade: 'S', canonRank: 'RARE LORE',
    treats: 'Deep Weeping Lacerations • Heavy Fluid Drainage',
    potencyNote: '+320% fluid absorption & continuous germ-killing irrigation.',
    tags: ['Deep Trauma', 'Absorbent'], icon: 'ShieldPlus', color: 'text-emerald-300', bg: 'bg-emerald-900/75', border: 'border-amber-400/60',
    summary: 'Spongy oak moss bound securely with marigold-soaked cobwebs into a thick trauma pad.',
    lore: 'Oak moss wicks away dirty wound fluid while marigold juice continuously disinfects torn tissue.'
  },
  hemostatic_dressing: {
    id: 'hemostatic_dressing', name: 'Horsetail-Web Clotting Pad', category: 'DRESSING', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'CANON DEN',
    treats: 'Active Battle Bleeding • Deep Claw & Bite Gashes',
    potencyNote: '+230% faster bleeding control on urgent battlefield injuries.',
    tags: ['Stops Bleeding', 'Battle Triage'], icon: 'ShieldAlert', color: 'text-lime-300', bg: 'bg-lime-900/70', border: 'border-lime-400/50',
    summary: 'Masticated horsetail pulp bound firmly against bleeding wounds with layered cobwebs.',
    lore: 'Horsetail silica triggers rapid platelet clotting while cobweb silk holds steady pressure.'
  },
  battlefield_trauma_pack: {
    id: 'battlefield_trauma_pack', name: 'Dual-Herb Battle Trauma Pack', category: 'DRESSING', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Critical Battle Gashes (Stops Bleeding + Prevents Sepsis)',
    potencyNote: '+365% survival boost—halts heavy bleeding AND sterilizes dirty claw wounds in one wrap!',
    tags: ['Masterwork', 'Ultimate Trauma Pad'], icon: 'ShieldPlus', color: 'text-amber-200', bg: 'bg-lime-950/85', border: 'border-amber-400/70',
    summary: 'Horsetail pulp and Marigold juice woven together inside layered cobwebs.',
    lore: 'Solves the classic battle dilemma: horsetail seals torn blood vessels while marigold immediately kills bacteria driven deep by enemy claws.'
  },
  osmotic_ratbite_salve: {
    id: 'osmotic_ratbite_salve', name: 'Honey-Burdock Sepsis Salve', category: 'DRESSING', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Severe Rat Bites • Abscesses • Deep Puncture Pus',
    potencyNote: '+340% infection clearance—uses honey’s osmotic pull to draw deep pus out!',
    tags: ['Masterwork', 'Draws Pus'], icon: 'Sparkles', color: 'text-amber-300', bg: 'bg-stone-800/90', border: 'border-amber-400/60',
    summary: 'Thick golden-brown salve blending Burdock Root paste with Wild Honey.',
    lore: 'Realistically, honey creates strong osmotic suction that pulls trapped anaerobic bacteria out of narrow rat punctures while burdock destroys the germs.'
  },
  ratbite_quarantine_wrap: {
    id: 'ratbite_quarantine_wrap', name: 'Burdock-Marigold Puncture Wrap', category: 'DRESSING', rarity: 'Rare',
    territory: 'Medicine Den Masterwork', grade: 'S', canonRank: 'RARE LORE',
    treats: 'Infected Limb Bites • Spreading Red Swelling',
    potencyNote: '+325% protection against spreading limb sepsis.',
    tags: ['Masterwork', 'Limb Quarantine'], icon: 'ShieldPlus', color: 'text-emerald-300', bg: 'bg-stone-900/85', border: 'border-amber-400/60',
    summary: 'Burdock root paste and Marigold juice bound over puncture wounds with clean cobwebs.',
    lore: 'Dual-action antimicrobial barrier stops rat-bite or fox-bite infections from spreading up the leg.'
  },
  knitbone_splint: {
    id: 'knitbone_splint', name: 'Comfrey-Moss Soft Joint Wrap', category: 'DRESSING', rarity: 'Rare',
    territory: 'Medicine Den Masterwork', grade: 'A', canonRank: 'RARE LORE',
    treats: 'Sprained Joints • Cracked Ribs • Bruised Shoulders',
    potencyNote: '+260% faster tendon and rib recovery with cushioned support.',
    tags: ['Joint Support', 'Rib Wrap'], icon: 'ShieldPlus', color: 'text-purple-300', bg: 'bg-purple-900/75', border: 'border-purple-400/60',
    summary: 'Plush oak moss packed with comfrey root mash and bound snugly in cobwebs.',
    lore: 'Ideal for ribs or shoulders where rigid sticks cannot be tied, keeping healing allantoin pressed against the injury.'
  },
  rigid_fracture_splint: {
    id: 'rigid_fracture_splint', name: 'Hazel-Comfrey Rigid Bone Splint', category: 'DRESSING', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Snapped Leg Bones • Dislocated Limbs',
    potencyNote: '+360% straight bone healing—prevents permanent limps from crooked breaks!',
    tags: ['Masterwork', 'Broken Legs'], icon: 'Hammer', color: 'text-amber-300', bg: 'bg-purple-950/85', border: 'border-amber-400/70',
    summary: 'Straight hazel twigs bound alongside a broken leg over Comfrey root mash using sturdy cobwebs.',
    lore: 'Realistically immobilizes fractured leg bones in proper alignment while comfrey accelerates new bone callus growth.'
  },
  vulnerary_ointment: {
    id: 'vulnerary_ointment', name: 'Goldenrod-Marigold Skin Salve', category: 'DRESSING', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'CANON DEN',
    treats: 'Torn Skin • Slow-Closing Battle Scars',
    potencyNote: '+220% faster scar-free skin closure.',
    tags: ['Skin Repair', 'Antiseptic'], icon: 'Heart', color: 'text-yellow-300', bg: 'bg-yellow-900/65', border: 'border-yellow-400/50',
    summary: 'Bright golden salve combining Goldenrod and Marigold juice.',
    lore: 'Marigold keeps the wound clean while goldenrod stimulates rapid new skin growth.'
  },
  dock_pad_balm: {
    id: 'dock_pad_balm', name: 'Dew-Softened Dock Pad Balm', category: 'DRESSING', rarity: 'Common',
    territory: 'Medicine Den Crafted', grade: 'B', canonRank: 'CANON DEN',
    treats: 'Sore Paw Pads • Mild Scrapes • Nettle Stings',
    potencyNote: '+150% longer cooling relief than dry dock leaves.',
    tags: ['Paw Pads', 'Cooling'], icon: 'Leaf', color: 'text-green-300', bg: 'bg-green-900/60', border: 'border-green-400/50',
    summary: 'Cool, hydrating leaf poultice softened with morning dew for battered paw pads.',
    lore: 'Rehydrates dry, cracked paw pad leather after long patrols.'
  },
  pawpad_shield_salve: {
    id: 'pawpad_shield_salve', name: 'Honey-Dock-Coltsfoot Pad Armor', category: 'DRESSING', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Fire-Burnt Paws • Deep Frostbite Cracks • Torn Pads',
    potencyNote: '+335% paw pad regeneration—seals cracks and prevents pad infection!',
    tags: ['Masterwork', 'Burn & Frost Paws'], icon: 'Sparkles', color: 'text-amber-300', bg: 'bg-green-950/85', border: 'border-amber-400/60',
    summary: 'Rich soothing balm blending Dock leaves, Coltsfoot, and Wild Honey.',
    lore: 'Dock cools heat burns, Coltsfoot softens cracked skin, and Honey prevents dirt from infecting open pad fissures.'
  },
  venom_drawing_balm: {
    id: 'venom_drawing_balm', name: 'Honey-Blackberry Sting Balm', category: 'DRESSING', rarity: 'Uncommon',
    territory: 'Advanced Apothecary', grade: 'A', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Multiple Wasp Stings • Severe Swelling & Blisters',
    potencyNote: '+235% swelling reduction via osmotic venom draw and cooling dock.',
    tags: ['Sting Balm', 'Anti-Swelling'], icon: 'Bug', color: 'text-emerald-300', bg: 'bg-emerald-900/70', border: 'border-emerald-400/50',
    summary: 'Cooling salve of Blackberry sting pulp, Dock leaves, and Wild Honey.',
    lore: 'Draws insect venom out of swollen skin while soothing burning pain.'
  },
  dental_abscess_paste: {
    id: 'dental_abscess_paste', name: 'Alder-Chervil Dental Paste', category: 'DRESSING', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'RARE LORE',
    treats: 'Cracked Teeth • Infected Gum Abscesses',
    potencyNote: '+225% relief—numbs tooth pain while disinfecting swollen gums.',
    tags: ['Dental Care', 'Antiseptic'], icon: 'TreePine', color: 'text-orange-300', bg: 'bg-orange-900/70', border: 'border-orange-400/50',
    summary: 'Medicated gum paste blending chewed Alder bark pulp with Chervil antiseptic juice.',
    lore: 'Alder tannins numb nerve pain while chervil clears infection around broken fangs.'
  },
  queen_recovery_paste: {
    id: 'queen_recovery_paste', name: 'Borage-Sorrel Queen’s Vitality Paste', category: 'DRESSING', rarity: 'Rare',
    territory: 'Medicine Den Masterwork', grade: 'S', canonRank: 'RARE LORE',
    treats: 'Exhausted Nursing Queens • Weak Kits • Starvation Recovery',
    potencyNote: '+330% boost to milk richness, appetite, and post-kitting stamina.',
    tags: ['Masterwork', 'Queen & Kit Care'], icon: 'Heart', color: 'text-blue-200', bg: 'bg-blue-950/85', border: 'border-amber-400/60',
    summary: 'Nourishing herbal paste of Borage leaves, tangy Sorrel, and Wild Honey.',
    lore: 'Borage boosts milk supply, Sorrel restores appetite, and Honey delivers instant energy.'
  },
  kitting_comfort_paste: {
    id: 'kitting_comfort_paste', name: 'Fennel-Poppy Kitting Paste', category: 'DRESSING', rarity: 'Rare',
    territory: 'Advanced Apothecary', grade: 'A', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Agonizing Labor Contractions • Exhausted Kitting Queens',
    potencyNote: '+240% balanced labor relief—eases sharp hip cramps without halting kitting.',
    tags: ['Kitting Care', 'Balanced Relief'], icon: 'Moon', color: 'text-indigo-200', bg: 'bg-indigo-900/70', border: 'border-indigo-400/50',
    summary: 'Measured blend of Fennel juice, crushed Poppy paste, and Wild Honey.',
    lore: 'Fennel relaxes painful hip spasms while a gentle trace of poppy eases exhaustion.'
  },
  shock_recovery_paste: {
    id: 'shock_recovery_paste', name: 'Thyme-Poppy Shock Recovery Paste', category: 'DRESSING', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'CANON DEN',
    treats: 'Severe Battle Shock • Grief & Trauma Collapse',
    potencyNote: '+235% faster stabilization of trembling, panicking, or grief-stricken cats.',
    tags: ['Battle Shock', 'Calming'], icon: 'Moon', color: 'text-emerald-200', bg: 'bg-indigo-900/65', border: 'border-emerald-400/50',
    summary: 'Sweetened paste of Poppy seeds, Wild Thyme, and Wild Honey.',
    lore: 'Thyme settles panic tremors while poppy eases acute physical pain.'
  },
  tick_bile_pad: {
    id: 'tick_bile_pad', name: 'Bile-Soaked Moss Pad', category: 'DRESSING', rarity: 'Uncommon',
    territory: 'Medicine Den Crafted', grade: 'A', canonRank: 'CANON DEN',
    treats: 'Clean Tick Removal on Elders & Warriors',
    potencyNote: '100% clean tick detachment while keeping foul bile off the healer’s tongue.',
    tags: ['Parasite Care', 'Elders'], icon: 'Bug', color: 'text-lime-300', bg: 'bg-lime-900/60', border: 'border-lime-400/50',
    summary: 'Tuft of soft oak moss saturated in mouse bile for dabbing onto ticks.',
    lore: 'Locks the bitter liquid inside moss fibers so apprentices can treat elders cleanly.'
  },
  resin_sealed_cast: {
    id: 'resin_sealed_cast', name: 'Pitch-Sealed Waterproof Cast', category: 'DRESSING', rarity: 'Rare',
    territory: 'ShadowClan / Advanced', grade: 'S', canonRank: 'ADVANCED / NON-CANON',
    treats: 'Limb Wounds Exposed to Swamp Mud, Rain, or Snow',
    potencyNote: '+315% waterproof seal—prevents marsh rot in RiverClan & ShadowClan territories!',
    tags: ['Masterwork', 'Waterproof Armor'], icon: 'ShieldPlus', color: 'text-amber-400', bg: 'bg-amber-950/85', border: 'border-amber-400/65',
    summary: 'Marigold juice and cobwebs sealed beneath a protective outer coat of Conifer Pitch.',
    lore: 'Realistically creates an airtight, waterproof shell over a germ-killing marigold inner wrap so mud and water cannot contaminate the wound.'
  },

  // ==========================================================================
  // CLASS VII: SYNTHESIZED LETHAL POISONS (7 GRADE-F HAZARDS)
  // ==========================================================================
  crushed_yew_pulp: {
    id: 'crushed_yew_pulp', name: 'Crushed Deathberry Pulp', category: 'TOXIN', rarity: 'Rare',
    territory: 'Dark Forest Forbidden', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — INSTANT LETHAL CARDIAC POISON',
    potencyNote: 'LETHAL (Grade F): Crushing yew seeds multiplies taxine heart-poisoning tenfold.',
    tags: ['Lethal Poison', 'Taxine'], icon: 'Skull', color: 'text-red-400', bg: 'bg-red-950/85', border: 'border-red-500/75',
    summary: 'Crushed scarlet yew flesh oozing deadly seed toxins. Stops a warrior’s heart almost instantaneously.',
    lore: 'Breaking the inner yew seed releases massive concentrations of taxine alkaloids.',
    warning: 'DEADLY HAZARD: Wash paws in swift running water immediately!'
  },
  sweetened_yew_paste: {
    id: 'sweetened_yew_paste', name: 'Honey-Masked Yew Paste', category: 'TOXIN', rarity: 'Rare',
    territory: 'Dark Forest Forbidden', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — DISGUISED ASSASSINATION POISON',
    potencyNote: 'LETHAL (Grade F): Wild honey completely hides yew’s bitter warning taste.',
    tags: ['Dark Forest Plot', 'Deceptive'], icon: 'Skull', color: 'text-red-400', bg: 'bg-red-950/90', border: 'border-red-500/80',
    summary: 'A treacherous mixture of Deathberries and Wild Honey designed to disguise fatal poison as cough syrup.',
    lore: 'Realistically, raw yew is bitterly repulsive so animals spit it out; sweet honey masks the bitterness until it is too late.',
    warning: 'HIGHEST VIOLATION OF THE MEDICINE CAT CODE.'
  },
  digitalis_draught: {
    id: 'digitalis_draught', name: 'Foxglove Cardiac Draught', category: 'TOXIN', rarity: 'Rare',
    territory: 'Dark Forest Forbidden', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — LETHAL HEART FAILURE DRAUGHT',
    potencyNote: 'LETHAL (Grade F): Looks identical to harmless herbal water; causes fatal heart arrest.',
    tags: ['Look-Alike Hazard', 'Lethal'], icon: 'Skull', color: 'text-rose-400', bg: 'bg-rose-950/85', border: 'border-rose-500/75',
    summary: 'Clear morning dew infused with crushed Foxglove seeds.',
    lore: 'Digitoxin causes fatal ventricular fibrillation within minutes of swallowing.',
    warning: 'Indistinguishable by sight from soothing herbal draughts.'
  },
  hemlock_draught: {
    id: 'hemlock_draught', name: 'Cicutoxin Hemlock Draught', category: 'TOXIN', rarity: 'Rare',
    territory: 'Dark Forest Forbidden', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — LETHAL SEIZURE & SUFFOCATION POISON',
    potencyNote: 'LETHAL (Grade F): Causes violent seizures and respiratory paralysis.',
    tags: ['Neurotoxin', 'Lethal'], icon: 'Skull', color: 'text-purple-400', bg: 'bg-purple-950/85', border: 'border-purple-500/75',
    summary: 'Potent dew extract steeped from Water Hemlock.',
    lore: 'Cicutoxin triggers relentless nervous system seizures and stops the diaphragm from breathing.',
    warning: 'No antidote exists once absorbed into the bloodstream.'
  },
  belladonna_syrup: {
    id: 'belladonna_syrup', name: 'Belladonna Night-Syrup', category: 'TOXIN', rarity: 'Rare',
    territory: 'Dark Forest Forbidden', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — LETHAL DELIRIUM & COMA SYRUP',
    potencyNote: 'LETHAL (Grade F): Sweetened nightshade extract causing coma and organ failure.',
    tags: ['Deliriant', 'Lethal'], icon: 'Skull', color: 'text-fuchsia-400', bg: 'bg-fuchsia-950/85', border: 'border-fuchsia-500/75',
    summary: 'Dark, sweet syrup compounded from Deadly Nightshade berries and Wild Honey.',
    lore: 'Tropane alkaloids shut down involuntary nerve control, leading to fatal overheating and coma.',
    warning: 'Strictly forbidden Dark Forest poison.'
  },
  holly_tainted_honey: {
    id: 'holly_tainted_honey', name: 'Holly-Tainted Honey Paste', category: 'TOXIN', rarity: 'Uncommon',
    territory: 'Dark Forest Forbidden', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — TOXIC BERRY PASTE (SEVERE VOMITING & SHOCK)',
    potencyNote: 'TOXIC (Grade F): Causes violent gastrointestinal poisoning and dehydration.',
    tags: ['Toxic Berry', 'Harmful'], icon: 'Skull', color: 'text-red-400', bg: 'bg-red-950/80', border: 'border-red-500/70',
    summary: 'Wild honey contaminated with crushed crimson Holly Berries.',
    lore: 'Saponins and ilicin trigger severe stomach inflammation, vomiting, and dangerous fluid loss.',
    warning: 'Harmful toxin—never confuse Holly Berries with Juniper or safe herbs.'
  },
  starclans_bane: {
    id: 'starclans_bane', name: 'StarClan’s Bane (Triple Venom)', category: 'TOXIN', rarity: 'Rare',
    territory: 'Place of No Stars', grade: 'F', canonRank: 'FORBIDDEN / DARK FOREST',
    treats: 'NONE — ULTIMATE TRIPLE-ORGAN LETHAL VENOM',
    potencyNote: 'ULTIMATE LETHALITY (Grade F): Simultaneous heart, brain, and lung collapse.',
    tags: ['Triple Toxin', 'Place of No Stars'], icon: 'Skull', color: 'text-red-500', bg: 'bg-black/95', border: 'border-red-600',
    summary: 'Simmered dark reduction combining Deathberries, Foxglove Seeds, and Water Hemlock.',
    lore: 'Unites taxine, digitalis, and cicutoxin into a single drop capable of stripping a Clan leader’s nine lives in rapid succession.',
    warning: 'ABOMINATION: Bury deep in barren earth or cast into swift river currents.'
  }
};

// ============================================================================
// 54 REALISTIC, CANON & FORBIDDEN SYNTHESIS RECIPES
// ============================================================================
const RECIPES = {};
const addRecipe = (action, ingredients, resultId) => {
  const key = `${action}|${[...ingredients].sort().join(',')}`;
  RECIPES[key] = resultId;
};

// 1. CHEW / MASTICATE (14 Recipes)
addRecipe('CHEW', ['marigold'], 'marigold_juice');
addRecipe('CHEW', ['horsetail'], 'horsetail_pulp');
addRecipe('CHEW', ['burdock_root'], 'burdock_paste');
addRecipe('CHEW', ['comfrey'], 'comfrey_mash');
addRecipe('CHEW', ['poppy_seeds'], 'poppy_paste');
addRecipe('CHEW', ['yarrow'], 'yarrow_mash');
addRecipe('CHEW', ['chervil'], 'chervil_juice');
addRecipe('CHEW', ['alder_bark'], 'alder_pulp');
addRecipe('CHEW', ['celandine'], 'celandine_drops');
addRecipe('CHEW', ['blackberry_leaves'], 'blackberry_sting_pulp');
addRecipe('CHEW', ['fennel'], 'fennel_juice');
addRecipe('CHEW', ['juniper_berries', 'thyme'], 'bellyache_mix');
addRecipe('CHEW', ['juniper_berries', 'ragwort'], 'ragwort_juniper_mash');
addRecipe('CHEW', ['deathberries'], 'crushed_yew_pulp');

// 2. STEEP / SOAK (12 Recipes)
addRecipe('STEEP', ['cobwebs', 'marigold_juice'], 'marigold_cobwebs');
addRecipe('STEEP', ['celandine_drops', 'morning_dew'], 'sterile_ocular_wash');
addRecipe('STEEP', ['catmint', 'morning_dew'], 'catmint_infusion');
addRecipe('STEEP', ['chickweed', 'coltsfoot', 'morning_dew'], 'whitecough_tea');
addRecipe('STEEP', ['feverfew', 'morning_dew'], 'feverfew_draught');
addRecipe('STEEP', ['borage', 'feverfew', 'morning_dew'], 'dual_fever_breaker');
addRecipe('STEEP', ['feverfew', 'lavender', 'morning_dew'], 'starclan_fever_calmer');
addRecipe('STEEP', ['borage', 'morning_dew'], 'borage_tonic');
addRecipe('STEEP', ['mallow_leaves', 'morning_dew', 'watermint'], 'gastric_soothing_tea');
addRecipe('STEEP', ['ash_charcoal', 'morning_dew'], 'activated_charcoal_slurry');
addRecipe('STEEP', ['foxglove_seeds', 'morning_dew'], 'digitalis_draught');
addRecipe('STEEP', ['water_hemlock', 'morning_dew'], 'hemlock_draught');

// 3. SIMMER / SUN-CURE (8 Recipes)
addRecipe('SIMMER', ['marigold_cobwebs'], 'sterile_marigold_gauze');
addRecipe('SIMMER', ['catmint', 'honey', 'morning_dew'], 'honeyed_catmint_syrup');
addRecipe('SIMMER', ['catmint', 'coltsfoot', 'honey'], 'greencough_elixir');
addRecipe('SIMMER', ['tansy', 'honey', 'morning_dew'], 'tansy_cough_syrup');
addRecipe('SIMMER', ['willow_bark', 'morning_dew'], 'salicin_decoction');
addRecipe('SIMMER', ['ragwort_juniper_mash', 'willow_bark', 'morning_dew'], 'elder_joint_elixir');
addRecipe('SIMMER', ['poppy_seeds', 'honey', 'morning_dew'], 'milk_of_poppy');
addRecipe('SIMMER', ['deathberries', 'foxglove_seeds', 'water_hemlock'], 'starclans_bane');

// 4. POULTICE / COMPOUND SALVE (13 Recipes)
addRecipe('POULTICE', ['burdock_paste', 'honey'], 'osmotic_ratbite_salve');
addRecipe('POULTICE', ['goldenrod', 'marigold_juice'], 'vulnerary_ointment');
addRecipe('POULTICE', ['dock', 'morning_dew'], 'dock_pad_balm');
addRecipe('POULTICE', ['coltsfoot', 'dock', 'honey'], 'pawpad_shield_salve');
addRecipe('POULTICE', ['blackberry_sting_pulp', 'dock', 'honey'], 'venom_drawing_balm');
addRecipe('POULTICE', ['alder_pulp', 'chervil_juice'], 'dental_abscess_paste');
addRecipe('POULTICE', ['borage', 'sorrel', 'honey'], 'queen_recovery_paste');
addRecipe('POULTICE', ['fennel_juice', 'poppy_paste', 'honey'], 'kitting_comfort_paste');
addRecipe('POULTICE', ['poppy_seeds', 'thyme', 'honey'], 'shock_recovery_paste');
addRecipe('POULTICE', ['mouse_bile', 'oak_moss'], 'tick_bile_pad');
addRecipe('POULTICE', ['deathberries', 'honey'], 'sweetened_yew_paste');
addRecipe('POULTICE', ['nightshade', 'honey'], 'belladonna_syrup');
addRecipe('POULTICE', ['holly_berries', 'honey'], 'holly_tainted_honey');

// 5. BIND / WEAVE DRESSING (7 Recipes)
addRecipe('BIND', ['cobwebs', 'marigold_juice', 'oak_moss'], 'antiseptic_moss_wrap');
addRecipe('BIND', ['horsetail_pulp', 'cobwebs'], 'hemostatic_dressing');
addRecipe('BIND', ['horsetail_pulp', 'marigold_juice', 'cobwebs'], 'battlefield_trauma_pack');
addRecipe('BIND', ['burdock_paste', 'marigold_juice', 'cobwebs'], 'ratbite_quarantine_wrap');
addRecipe('BIND', ['comfrey_mash', 'oak_moss', 'cobwebs'], 'knitbone_splint');
addRecipe('BIND', ['comfrey_mash', 'clean_sticks', 'cobwebs'], 'rigid_fracture_splint');
addRecipe('BIND', ['pine_resin', 'marigold_juice', 'cobwebs'], 'resin_sealed_cast');

// ============================================================================
// PREPARATION PROTOCOLS
// ============================================================================
const ACTIONS = {
  CHEW: { 
    id: 'CHEW', name: 'Masticate / Crush', icon: 'Fingerprint', desc: 'Crush leaves, roots, or seeds to break cell walls and express raw medicinal juices.', 
    color: 'text-lime-400', stroke: '#a3e635', bg: 'bg-lime-950/80', border: 'border-lime-500/50',
    theme: { bg: 'from-lime-950/60 via-slate-950 to-[#02050c]', core: 'bg-lime-500/20' }
  },
  STEEP: { 
    id: 'STEEP', name: 'Soak / Dew-Steep', icon: 'Droplets', desc: 'Soak cobwebs in expressed herbal juices or steep herbs in pure morning dew.', 
    color: 'text-cyan-400', stroke: '#22d3ee', bg: 'bg-cyan-950/80', border: 'border-cyan-500/50',
    theme: { bg: 'from-cyan-950/65 via-slate-950 to-[#02050c]', core: 'bg-cyan-500/20' }
  },
  SIMMER: { 
    id: 'SIMMER', name: 'Sun-Cure / Simmer', icon: 'Sun', desc: 'Sun-cure soaked cobwebs into sterile gauze or simmer potent concentrated elixirs.', 
    color: 'text-amber-400', stroke: '#fbbf24', bg: 'bg-amber-950/80', border: 'border-amber-500/50',
    theme: { bg: 'from-amber-950/60 via-slate-950 to-[#02050c]', core: 'bg-amber-500/20' }
  },
  POULTICE: { 
    id: 'POULTICE', name: 'Compound Salve', icon: 'FlaskConical', desc: 'Blend juices, wild honey, moss, or bile into cohesive salves and recovery pastes.', 
    color: 'text-purple-400', stroke: '#c084fc', bg: 'bg-purple-950/80', border: 'border-purple-500/50',
    theme: { bg: 'from-purple-950/65 via-slate-950 to-[#02050c]', core: 'bg-purple-500/20' }
  },
  BIND: { 
    id: 'BIND', name: 'Weave & Dress', icon: 'Network', desc: 'Assemble multi-layer cobweb trauma dressings, waterproof casts, and rigid splints.', 
    color: 'text-emerald-400', stroke: '#34d399', bg: 'bg-emerald-950/80', border: 'border-emerald-500/50',
    theme: { bg: 'from-emerald-950/65 via-slate-950 to-[#02050c]', core: 'bg-emerald-500/20' }
  },
};

const CATEGORIES = ['HERB', 'BASE', 'TOXIN', 'JUICE', 'DRAUGHT', 'DRESSING'];

const TERRITORIES = [
  'ALL TERRITORIES',
  'ThunderClan',
  'RiverClan',
  'WindClan',
  'ShadowClan',
  'SkyClan / Gorge',
  'Highstones / Moonpool',
  'Twolegplace',
  'Crafted / Forbidden'
];

export default function App() {
  const [activeTab, setActiveTab] = useState('lab'); 
  const [bench, setBench] = useState([null, null, null, null]);
  const [selectedAction, setSelectedAction] = useState('CHEW');
  
  // Start with all wild foraged Herbs, Natural Bases, and Wild Toxins
  const initialInventory = Object.keys(ITEMS).filter(id => 
    ['HERB', 'BASE', 'TOXIN'].includes(ITEMS[id].category) && 
    !ITEMS[id].territory.includes('Crafted') && 
    !ITEMS[id].territory.includes('Forbidden') &&
    !ITEMS[id].territory.includes('Masterwork') &&
    !ITEMS[id].territory.includes('Apothecary') &&
    !ITEMS[id].territory.includes('No Stars')
  );
  const [inventory, setInventory] = useState(initialInventory);
  const [discoveredItems, setDiscoveredItems] = useState([...initialInventory]);
  
  const [systemMsg, setSystemMsg] = useState({ text: '', type: 'info', id: 0 });
  const [inspectedItem, setInspectedItem] = useState('marigold');
  const [inventoryFilter, setInventoryFilter] = useState('ALL');
  const [territoryFilter, setTerritoryFilter] = useState('ALL TERRITORIES');
  const [searchQuery, setSearchQuery] = useState('');
  const [healerInstincts, setHealerInstincts] = useState(true);
  
  // Crafting state machine: 'idle' | 'processing' | 'success' | 'error'
  const [craftState, setCraftState] = useState('idle');
  const [craftedResult, setCraftedResult] = useState(null);

  const notify = (text, type) => {
    setSystemMsg({ text, type, id: Date.now() });
  };

  useEffect(() => {
    if (systemMsg.text) {
      const timer = setTimeout(() => setSystemMsg({ text: '', type: 'info', id: 0 }), 4200);
      return () => clearTimeout(timer);
    }
  }, [systemMsg.id]);

  const handleAddToBench = (itemId) => {
    if (craftState !== 'idle') return;
    const emptySlotIndex = bench.findIndex(slot => slot === null);
    if (emptySlotIndex === -1) {
      notify('Mortar capacity full (4/4). Remove an herb to add another.', 'error');
      return;
    }
    const newBench = [...bench];
    newBench[emptySlotIndex] = itemId;
    setBench(newBench);
    setInspectedItem(itemId);
  };

  const handleRemoveFromBench = (index) => {
    if (craftState !== 'idle') return;
    const newBench = [...bench];
    newBench[index] = null;
    setBench(newBench);
  };

  const clearBench = () => {
    if (craftState === 'idle') {
      setBench([null, null, null, null]);
    }
  };

  const handleCraft = () => {
    const activeIngredients = bench.filter(item => item !== null);
    if (activeIngredients.length === 0 || craftState !== 'idle') return;
    
    setCraftState('processing');
    setCraftedResult(null);

    setTimeout(() => {
      const sortedBench = [...activeIngredients].sort().join(',');
      const recipeKey = `${selectedAction}|${sortedBench}`;
      const resultId = RECIPES[recipeKey];

      if (resultId) {
        setCraftState('success');
        const craftedItem = ITEMS[resultId];
        setCraftedResult(craftedItem);
        
        if (craftedItem.grade === 'F') {
          notify(`DARK FOREST HAZARD: Synthesized [${craftedItem.name}] — Grade F Toxic!`, 'error');
        } else {
          notify(`Synthesis Complete: [${craftedItem.name}] • ${GRADE_META[craftedItem.grade].label}`, 'success');
        }
        
        if (!discoveredItems.includes(resultId)) {
          setDiscoveredItems(prev => [...prev, resultId]);
        }
        if (!inventory.includes(resultId)) {
          setInventory(prev => [...prev, resultId]);
        }
        
        setTimeout(() => {
          clearBench();
          setCraftState('idle');
          setInspectedItem(resultId);
        }, 2300);

      } else {
        setCraftState('error');
        notify('Inert Mixture: These ingredients do not react under this preparation method.', 'error');
        
        setTimeout(() => {
          clearBench();
          setCraftState('idle');
        }, 1200);
      }
    }, 1250);
  };

  const getIcon = (iconName, className) => {
    const Icons = { 
      Leaf, Flame, Droplets, Droplet, BookOpen, FlaskConical, ShieldPlus, 
      Heart, Activity, Coffee, Hexagon, Beaker, TreePine,
      Sparkles, Bug, Hammer, Grape, Moon, Skull, Archive, TestTube,
      ShieldAlert, Microscope, Database, Fingerprint, Dna, Cross, Info,
      Network, Compass, Eye, Sun, Search, Lightbulb
    };
    const IconCmp = Icons[iconName] || Info;
    return <IconCmp className={className} />;
  };

  const matchesTerritory = (item, filter) => {
    if (filter === 'ALL TERRITORIES') return true;
    const t = item.territory.toLowerCase();
    if (filter === 'ThunderClan') return t.includes('thunderclan') || t.includes('old forest') || t.includes('lake') || t.includes('all clan');
    if (filter === 'RiverClan') return t.includes('riverclan') || t.includes('marsh') || t.includes('lake') || t.includes('stream') || t.includes('all clan');
    if (filter === 'WindClan') return t.includes('windclan') || t.includes('moor') || t.includes('meadow') || t.includes('all clan');
    if (filter === 'ShadowClan') return t.includes('shadowclan') || t.includes('pine') || t.includes('bog') || t.includes('ravine') || t.includes('all clan');
    if (filter === 'SkyClan / Gorge') return t.includes('skyclan') || t.includes('gorge') || t.includes('deepsands');
    if (filter === 'Highstones / Moonpool') return t.includes('highstones') || t.includes('moonpool');
    if (filter === 'Twolegplace') return t.includes('twolegplace');
    if (filter === 'Crafted / Forbidden') return t.includes('crafted') || t.includes('apothecary') || t.includes('forbidden') || t.includes('no stars') || t.includes('masterwork');
    return true;
  };

  const matchesSearch = (item, q) => {
    if (!q.trim()) return true;
    const needle = q.toLowerCase();
    return (
      item.name.toLowerCase().includes(needle) ||
      item.treats.toLowerCase().includes(needle) ||
      item.territory.toLowerCase().includes(needle) ||
      item.tags.some(tag => tag.toLowerCase().includes(needle))
    );
  };

  const displayInventory = useMemo(() => {
    let uniqueIds = [...inventory];
    if (inventoryFilter !== 'ALL') {
      uniqueIds = uniqueIds.filter(id => ITEMS[id].category === inventoryFilter);
    }
    if (territoryFilter !== 'ALL TERRITORIES') {
      uniqueIds = uniqueIds.filter(id => matchesTerritory(ITEMS[id], territoryFilter));
    }
    if (searchQuery.trim()) {
      uniqueIds = uniqueIds.filter(id => matchesSearch(ITEMS[id], searchQuery));
    }
    return uniqueIds
      .sort((a, b) => ITEMS[a].name.localeCompare(ITEMS[b].name))
      .map(id => ({ id, ...ITEMS[id] }));
  }, [inventory, inventoryFilter, territoryFilter, searchQuery]);

  // Count how many recipes exist for the active protocol and how many are discovered
  const protocolStats = useMemo(() => {
    const entries = Object.entries(RECIPES).filter(([key]) => key.startsWith(`${selectedAction}|`));
    const discovered = entries.filter(([_, resId]) => discoveredItems.includes(resId));
    return { total: entries.length, discovered: discovered.length };
  }, [selectedAction, discoveredItems]);

  // Medicine Cat Instincts: checks exact match & potential formulas containing current mortar items
  const mortarInstincts = useMemo(() => {
    const active = bench.filter(i => i !== null);
    if (active.length === 0) return null;

    const sortedActive = [...active].sort();
    const exactKey = `${selectedAction}|${sortedActive.join(',')}`;
    const exactMatchId = RECIPES[exactKey] || null;

    // Check which protocols have an exact match for these exact items
    const exactProtocols = Object.keys(ACTIONS).filter(act => Boolean(RECIPES[`${act}|${sortedActive.join(',')}`]));

    // Check if current items are a valid subset of any recipe (for any action)
    const matchingRecipes = Object.entries(RECIPES).filter(([key]) => {
      const [_, ingStr] = key.split('|');
      const reqs = ingStr.split(',');
      if (active.length > reqs.length) return false;
      // Count frequencies to ensure exact subset match
      const reqCounts = {};
      reqs.forEach(r => { reqCounts[r] = (reqCounts[r] || 0) + 1; });
      return active.every(a => {
        if (!reqCounts[a]) return false;
        reqCounts[a]--;
        return true;
      });
    });

    const undiscoveredPaths = matchingRecipes.filter(([_, resId]) => !discoveredItems.includes(resId)).length;

    return {
      exactMatchId,
      exactProtocols,
      totalCompatible: matchingRecipes.length,
      undiscoveredPaths
    };
  }, [bench, selectedAction, discoveredItems]);

  const activeTheme = ACTIONS[selectedAction].theme;
  const activeIngredientsCount = bench.filter(i => i !== null).length;

  const conduitPaths = [
    "M 100,0 C 100,90 400,70 400,160",
    "M 300,0 C 300,85 400,75 400,160",
    "M 500,0 C 500,85 400,75 400,160",
    "M 700,0 C 700,90 400,70 400,160"
  ];

  const openDossier = (itemId) => {
    setInspectedItem(itemId);
    setActiveTab('index');
  };

  return (
    <div className="flex flex-col h-screen w-full bg-[#02050c] text-slate-300 font-mono overflow-hidden selection:bg-emerald-900/50 relative">
      
      {/* =====================================================================
          STARCLAN & MOONLIT FOREST ATMOSPHERIC BACKGROUND LAYERS
         ===================================================================== */}
      <div className={`absolute inset-0 bg-[radial-gradient(ellipse_at_50%_-10%,_var(--tw-gradient-stops))] ${activeTheme.bg} transition-all duration-1000 pointer-events-none z-0 opacity-95`}></div>
      
      {/* Silverpelt Starfield & Floating StarClan Motes */}
      <div className="absolute inset-0 pointer-events-none z-0 overflow-hidden">
        <div className="star-mote left-[12%] top-[18%] animation-delay-0"></div>
        <div className="star-mote left-[28%] top-[65%] animation-delay-1000"></div>
        <div className="star-mote left-[48%] top-[24%] animation-delay-2000"></div>
        <div className="star-mote left-[68%] top-[72%] animation-delay-500"></div>
        <div className="star-mote left-[84%] top-[30%] animation-delay-1500"></div>
        <div className="star-mote left-[91%] top-[80%] animation-delay-2500"></div>
      </div>

      {/* Precision Botanical Grid */}
      <div 
        className="absolute inset-0 opacity-[0.045] pointer-events-none z-0" 
        style={{ 
          backgroundImage: 'linear-gradient(rgba(255,255,255,0.14) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.14) 1px, transparent 1px)', 
          backgroundSize: '36px 36px',
          maskImage: 'radial-gradient(circle at 50% 45%, black 35%, transparent 90%)',
          WebkitMaskImage: 'radial-gradient(circle at 50% 45%, black 35%, transparent 90%)'
        }}
      ></div>
      <div className="absolute inset-0 bg-[radial-gradient(circle_at_center,transparent_40%,rgba(2,5,12,0.88)_100%)] pointer-events-none z-0"></div>
      
      {/* =====================================================================
          HEADER: MEDICINE CAT DEN & SILVERPELT TELEMETRY
         ===================================================================== */}
      <header className="flex-shrink-0 flex items-center justify-between px-4 sm:px-8 py-3 bg-slate-950/90 backdrop-blur-2xl border-b border-white/[0.08] z-30 relative shadow-[0_10px_30px_rgba(0,0,0,0.65)]">
        <div className="absolute bottom-0 left-0 w-full h-[1px] bg-gradient-to-r from-transparent via-emerald-400/50 to-transparent"></div>
        
        <div className="flex items-center gap-3.5 sm:gap-5">
          <div className="relative group hidden sm:flex items-center justify-center w-11 h-11">
            <div className="absolute inset-0 bg-emerald-400 rounded-xl blur-xl opacity-25 group-hover:opacity-55 transition-opacity duration-500"></div>
            <div className="w-full h-full bg-gradient-to-b from-slate-900 to-slate-950 border border-emerald-400/40 rounded-xl relative flex items-center justify-center shadow-[inset_0_1px_1px_rgba(255,255,255,0.15)]">
              <Moon className="w-5 h-5 text-emerald-300 relative z-10 drop-shadow-[0_0_10px_rgba(52,211,153,0.75)]" />
              <Sparkles className="w-3 h-3 text-amber-300 absolute top-1.5 right-1.5 animate-pulse" />
            </div>
          </div>
          <div>
            <div className="flex items-center gap-2.5">
              <h1 className="text-base sm:text-xl lg:text-2xl font-black tracking-[0.15em] uppercase bg-clip-text text-transparent bg-gradient-to-r from-white via-emerald-100 to-slate-400 drop-shadow-sm">
                Moonpool <span className="text-emerald-400 drop-shadow-[0_0_15px_rgba(52,211,153,0.4)]">Apothecary</span>
              </h1>
              <span className="hidden xl:inline-block px-2 py-0.5 text-[9px] font-bold tracking-widest uppercase rounded bg-emerald-950/70 border border-emerald-400/30 text-emerald-300">
                54 FORMULAS • 85 SPECIMENS
              </span>
            </div>
            <div className="hidden sm:flex items-center gap-3 text-[10px] text-slate-400 font-bold uppercase tracking-[0.2em] mt-0.5">
               <span className="flex items-center gap-1.5 text-emerald-300/90">
                 <span className="w-1.5 h-1.5 rounded-full bg-emerald-400 shadow-[0_0_8px_#34d399] animate-pulse"></span>
                 SILVERPELT_ACTIVE
               </span>
               <span className="w-1 h-1 rounded-full bg-slate-700"></span>
               <span className="text-slate-300 flex items-center gap-1.5">
                 <Database className="w-3 h-3 text-emerald-400" /> {discoveredItems.length}/{Object.keys(ITEMS).length} Cataloged
               </span>
            </div>
          </div>
        </div>
        
        <div className="flex items-center gap-2 sm:gap-3">
          {/* Toggleable Medicine Cat Instincts Helper */}
          <button
            onClick={() => setHealerInstincts(prev => !prev)}
            title="Toggle Healer Instincts (shows reaction clues when herbs are placed in the mortar)"
            className={`px-2.5 sm:px-3.5 py-2 rounded-xl text-[9px] sm:text-[10px] font-bold uppercase tracking-wider border transition-all flex items-center gap-1.5 ${
              healerInstincts
                ? 'bg-amber-950/60 border-amber-400/45 text-amber-200 shadow-[0_0_15px_rgba(251,191,36,0.2)]'
                : 'bg-slate-900/70 border-white/10 text-slate-500 hover:text-slate-300'
            }`}
          >
            <Lightbulb className={`w-3.5 h-3.5 ${healerInstincts ? 'text-amber-300' : 'text-slate-500'}`} />
            <span className="hidden md:inline">Instincts: {healerInstincts ? 'ON' : 'OFF'}</span>
          </button>

          <div className="flex bg-slate-900/90 p-1 rounded-xl border border-white/10 shadow-[inset_0_2px_6px_rgba(0,0,0,0.65)] backdrop-blur-md">
            <button 
              onClick={() => setActiveTab('lab')}
              className={`px-3 sm:px-5 py-2 rounded-lg text-[10px] sm:text-xs font-bold tracking-[0.16em] uppercase transition-all duration-300 flex items-center gap-2 relative overflow-hidden border ${activeTab === 'lab' ? 'text-emerald-300 shadow-[0_0_25px_rgba(16,185,129,0.25)] border-emerald-400/40 bg-gradient-to-b from-emerald-900/50 to-emerald-950/70' : 'text-slate-500 hover:text-slate-300 border-transparent hover:bg-white/5'}`}
            >
              {activeTab === 'lab' && <div className="absolute top-0 left-2 right-2 h-[1px] bg-gradient-to-r from-transparent via-emerald-300 to-transparent"></div>}
              <Microscope className="w-4 h-4 relative z-10" /> <span className="hidden sm:inline relative z-10">Medicine Den</span>
            </button>
            <button 
              onClick={() => setActiveTab('index')}
              className={`px-3 sm:px-5 py-2 rounded-lg text-[10px] sm:text-xs font-bold tracking-[0.16em] uppercase transition-all duration-300 flex items-center gap-2 relative overflow-hidden border ${activeTab === 'index' ? 'text-emerald-300 shadow-[0_0_25px_rgba(16,185,129,0.25)] border-emerald-400/40 bg-gradient-to-b from-emerald-900/50 to-emerald-950/70' : 'text-slate-500 hover:text-slate-300 border-transparent hover:bg-white/5'}`}
            >
              {activeTab === 'index' && <div className="absolute top-0 left-2 right-2 h-[1px] bg-gradient-to-r from-transparent via-emerald-300 to-transparent"></div>}
              <BookOpen className="w-4 h-4 relative z-10" /> <span className="hidden sm:inline relative z-10">Herb Codex</span>
            </button>
          </div>
        </div>
      </header>

      {/* FLOATING SYSTEM NOTIFICATION */}
      <div className="absolute top-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none transition-all duration-300 w-[92%] max-w-lg">
        {systemMsg.text && (
          <div className={`px-5 py-3.5 rounded-xl border shadow-2xl flex items-center gap-4 animate-in slide-in-from-top-4 fade-in backdrop-blur-2xl relative overflow-hidden ${
            systemMsg.type === 'error' ? 'bg-red-950/95 border-red-500/70 text-red-100 shadow-[0_10px_40px_rgba(239,68,68,0.45)]' : 
            systemMsg.type === 'success' ? 'bg-emerald-950/95 border-emerald-400/70 text-emerald-100 shadow-[0_10px_40px_rgba(16,185,129,0.45)]' : 
            'bg-slate-900/95 border-white/15 text-slate-200'
          }`}>
            <div className={`p-2 rounded-lg flex-shrink-0 border ${systemMsg.type === 'error' ? 'bg-red-900/70 border-red-400/50 text-red-300' : systemMsg.type === 'success' ? 'bg-emerald-900/70 border-emerald-400/50 text-emerald-300' : 'bg-white/10 border-white/10'}`}>
              {systemMsg.type === 'success' ? <CheckCircle2 className="w-5 h-5" /> : 
               systemMsg.type === 'error' ? <Skull className="w-5 h-5" /> : <Info className="w-5 h-5" />}
            </div>
            <span className="font-bold tracking-wider text-[10px] sm:text-xs uppercase leading-snug">{systemMsg.text}</span>
          </div>
        )}
      </div>

      <main className="flex-1 overflow-hidden relative flex flex-col md:flex-row z-10">
        
        {/* ===================================================================
            TAB 1: MEDICINE DEN (HERB STORES & SYNTHESIS MORTAR)
           =================================================================== */}
        <div className={`absolute inset-0 flex flex-col md:flex-row transition-opacity duration-500 ${activeTab === 'lab' ? 'opacity-100 z-10' : 'opacity-0 pointer-events-none'}`}>
          
          {/* LEFT SIDEBAR: CLAN HERB STORES, SEARCH & TERRITORY FILTER */}
          <div className="w-full md:w-[400px] lg:w-[450px] md:h-full h-[46%] flex-shrink-0 border-b md:border-b-0 md:border-r border-white/[0.08] bg-slate-950/70 flex flex-col shadow-[20px_0_50px_rgba(0,0,0,0.5)] z-20 relative backdrop-blur-2xl">
            
            <div className="p-3.5 sm:p-4 border-b border-white/[0.08] bg-slate-950/90 sticky top-0 z-10 space-y-2">
              <div className="flex items-center justify-between">
                <h2 className="font-bold text-slate-200 flex items-center gap-2 text-[10px] sm:text-xs uppercase tracking-[0.2em]">
                  <Archive className="w-4 h-4 text-emerald-400" /> Herb Stores
                </h2>
                <span className="text-emerald-300 bg-emerald-950/45 px-2.5 py-0.5 rounded-md border border-emerald-500/25 font-mono text-[10px] font-bold">
                  {displayInventory.length} / {inventory.length}
                </span>
              </div>

              {/* Search by Symptom, Herb Name, or Tag */}
              <div className="relative">
                <Search className="w-3.5 h-3.5 text-slate-500 absolute left-2.5 top-1/2 -translate-y-1/2 pointer-events-none" />
                <input
                  type="text"
                  value={searchQuery}
                  onChange={(e) => setSearchQuery(e.target.value)}
                  placeholder="Search herb or symptom (e.g. fever, rat, pain)..."
                  className="w-full bg-slate-900/90 border border-white/10 rounded-lg pl-8 pr-7 py-1.5 text-[10px] sm:text-[11px] text-slate-200 placeholder:text-slate-500 focus:outline-none focus:border-emerald-400/50"
                />
                {searchQuery && (
                  <button
                    onClick={() => setSearchQuery('')}
                    className="absolute right-2 top-1/2 -translate-y-1/2 text-slate-500 hover:text-white text-xs"
                  >
                    ×
                  </button>
                )}
              </div>

              {/* Territory Selector Dropdown */}
              <div className="flex items-center gap-2 bg-slate-900/90 border border-white/10 rounded-lg px-2.5 py-1.5">
                <Compass className="w-3.5 h-3.5 text-emerald-400 flex-shrink-0" />
                <select
                  value={territoryFilter}
                  onChange={(e) => setTerritoryFilter(e.target.value)}
                  className="w-full bg-transparent text-[10px] sm:text-[11px] font-bold uppercase tracking-wider text-slate-200 focus:outline-none cursor-pointer"
                >
                  {TERRITORIES.map(terr => (
                    <option key={terr} value={terr} className="bg-slate-950 text-slate-200">
                      {terr === 'ALL TERRITORIES' ? 'Territory: All Regions' : `Territory: ${terr}`}
                    </option>
                  ))}
                </select>
              </div>

              {/* Category Filter Pills */}
              <div className="flex flex-wrap gap-1">
                 {['ALL', ...CATEGORIES].map(f => (
                   <button 
                     key={f}
                     onClick={() => setInventoryFilter(f)}
                     className={`flex-1 text-[8px] sm:text-[9px] font-bold py-1.5 px-1 rounded-md border uppercase tracking-wider transition-all duration-200 ${inventoryFilter === f ? 'bg-emerald-950/75 text-emerald-300 border-emerald-400/50 shadow-[0_0_12px_rgba(16,185,129,0.25)]' : 'bg-slate-900/50 text-slate-500 border-white/[0.06] hover:text-slate-200 hover:border-white/15'}`}
                   >
                     {f}
                   </button>
                 ))}
              </div>
            </div>
            
            {/* Specimen Cards Grid */}
            <div className="flex-1 overflow-y-auto p-3.5 custom-scrollbar relative">
              {displayInventory.length === 0 ? (
                <div className="h-full flex flex-col items-center justify-center text-center p-6 text-slate-500">
                  <Compass className="w-8 h-8 mb-2 opacity-40" />
                  <p className="text-xs uppercase tracking-widest mb-2">No matching herbs or remedies found.</p>
                  <button
                    onClick={() => {
                      setInventoryFilter('ALL');
                      setTerritoryFilter('ALL TERRITORIES');
                      setSearchQuery('');
                    }}
                    className="px-3 py-1.5 rounded-lg bg-slate-900 border border-white/10 text-[10px] text-emerald-300 uppercase tracking-wider hover:border-emerald-400/40"
                  >
                    Reset Filters
                  </button>
                </div>
              ) : (
                <div className="grid grid-cols-2 gap-2.5 pb-20 md:pb-4">
                  {displayInventory.map(item => {
                    const gradeStyle = GRADE_META[item.grade] || GRADE_META.C;
                    return (
                      <div
                        key={item.id}
                        onClick={() => handleAddToBench(item.id)}
                        onMouseEnter={() => setInspectedItem(item.id)}
                        role="button"
                        tabIndex={0}
                        onKeyDown={(e) => e.key === 'Enter' && handleAddToBench(item.id)}
                        className={`p-3 rounded-xl border bg-gradient-to-b from-slate-900/85 to-slate-950/95 transition-all duration-300 text-left group relative flex flex-col h-[142px] justify-between overflow-hidden shadow-[inset_0_1px_0_rgba(255,255,255,0.07)] cursor-pointer
                          ${craftState !== 'idle' || bench.filter(i=>i===null).length === 0 
                            ? 'opacity-45 cursor-not-allowed grayscale-[40%]' 
                            : 'hover:from-slate-800/95 hover:to-slate-900/95 hover:border-emerald-400/60 hover:shadow-[0_10px_25px_rgba(0,0,0,0.6),0_0_18px_rgba(16,185,129,0.16)] hover:-translate-y-0.5 active:scale-[0.98]'
                          } ${item.border}`}
                      >
                        <div className="absolute inset-0 bg-gradient-to-br from-white/[0.05] to-transparent opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none"></div>
                        
                        {/* Top Row: Icon + Grade Emblem + Quick Inspect */}
                        <div className="flex justify-between items-start w-full relative z-10">
                          <div className={`w-9 h-9 rounded-xl ${item.bg} flex items-center justify-center border border-white/15 shadow-[inset_0_1px_2px_rgba(255,255,255,0.18)] group-hover:scale-105 transition-transform duration-300`}>
                            {getIcon(item.icon, `w-4.5 h-4.5 ${item.color} drop-shadow-sm`)}
                          </div>
                          <div className="flex items-center gap-1.5">
                            <span className={`w-5 h-5 rounded-md border text-[10px] font-black flex items-center justify-center ${gradeStyle.badge}`} title={gradeStyle.label}>
                              {gradeStyle.short}
                            </span>
                            <button
                              type="button"
                              onClick={(e) => {
                                e.stopPropagation();
                                openDossier(item.id);
                              }}
                              title="Read Full Herb Guide & Recipe"
                              className="w-5 h-5 rounded-md bg-slate-900/90 border border-white/10 text-slate-400 hover:text-emerald-300 hover:border-emerald-400/50 flex items-center justify-center transition-colors"
                            >
                              <Eye className="w-3 h-3" />
                            </button>
                          </div>
                        </div>
                        
                        {/* Bottom Info: Name + Treats + Territory */}
                        <div className="relative z-10 mt-1.5">
                          <h4 className="font-bold text-[10px] sm:text-[11px] text-slate-100 leading-tight line-clamp-1 group-hover:text-white transition-colors">
                            {item.name}
                          </h4>
                          <p className="text-[8.5px] text-emerald-300/85 line-clamp-1 mt-0.5 font-sans">
                            {item.treats}
                          </p>
                          <div className="flex items-center gap-1 mt-1 text-[8px] text-slate-400 truncate">
                            <Map className="w-2.5 h-2.5 text-slate-500 flex-shrink-0" />
                            <span className="truncate">{item.territory}</span>
                          </div>
                          <div className="flex items-center justify-between mt-1 pt-1 border-t border-white/[0.05]">
                            <span className="text-[7.5px] font-bold uppercase tracking-[0.16em] text-slate-500">{item.category}</span>
                            <span className="text-[8px] text-emerald-400 opacity-0 group-hover:opacity-100 transition-opacity font-bold">+ MORTAR</span>
                          </div>
                        </div>
                      </div>
                    );
                  })}
                </div>
              )}
            </div>
          </div>

          {/* RIGHT PANEL: PREPARATION PROTOCOL & MOONPOOL SYNTHESIS CHAMBER */}
          <div className="flex-1 flex flex-col relative overflow-hidden min-w-0 bg-transparent">
            
            {/* Protocol Selector Strip (with Instinct Highlighting) */}
            <div className="px-4 py-3 sm:px-6 sm:py-3.5 bg-slate-950/85 backdrop-blur-2xl border-b border-white/[0.08] flex justify-center gap-2 sm:gap-2.5 z-30 shadow-xl relative overflow-x-auto custom-scrollbar whitespace-nowrap scroll-smooth">
               {Object.values(ACTIONS).map(action => {
                 const hasExactProtocolMatch = healerInstincts && mortarInstincts?.exactProtocols.includes(action.id);
                 return (
                   <button
                     key={action.id}
                     onClick={() => craftState === 'idle' && setSelectedAction(action.id)}
                     disabled={craftState !== 'idle'}
                     className={`flex-shrink-0 flex items-center justify-center gap-2.5 px-3.5 sm:px-4.5 py-2.5 rounded-xl border transition-all duration-300 relative overflow-hidden ${
                       selectedAction === action.id 
                        ? `${action.bg} ${action.border} shadow-[0_0_25px_rgba(0,0,0,0.65),inset_0_1px_0_rgba(255,255,255,0.22)] scale-100 z-10` 
                        : hasExactProtocolMatch
                        ? `border-amber-400/60 bg-amber-950/35 text-amber-200 shadow-[0_0_18px_rgba(251,191,36,0.25)]`
                        : `border-white/[0.06] bg-slate-900/50 text-slate-500 ${craftState === 'idle' ? 'hover:bg-slate-800/80 hover:border-white/15 hover:text-slate-200' : 'opacity-40 cursor-not-allowed'}`
                     }`}
                   >
                     {selectedAction === action.id && (
                       <>
                         <div className="absolute inset-0 bg-gradient-to-t from-white/10 to-transparent pointer-events-none"></div>
                         <div className="absolute top-0 left-3 right-3 h-[1px] bg-white/40"></div>
                       </>
                     )}
                     {hasExactProtocolMatch && selectedAction !== action.id && (
                       <span className="absolute top-1 right-1 w-2 h-2 rounded-full bg-amber-300 animate-ping"></span>
                     )}
                     <div className={`relative z-10 p-1.5 rounded-lg transition-colors ${selectedAction === action.id ? 'bg-black/45 shadow-inner' : 'bg-transparent'}`}>
                       {getIcon(action.icon, `w-4 h-4 ${selectedAction === action.id ? action.color : hasExactProtocolMatch ? 'text-amber-300' : 'text-inherit'}`)}
                     </div>
                     <div className="text-left hidden lg:block relative z-10">
                       <div className={`font-bold text-[10px] tracking-[0.16em] uppercase ${selectedAction === action.id ? 'text-white drop-shadow-md' : 'text-inherit'}`}>{action.name}</div>
                     </div>
                   </button>
                 );
               })}
            </div>

            {/* Central Moonpool Synthesis Canvas */}
            <div className="flex-1 flex flex-col items-center justify-center relative overflow-hidden p-4 sm:p-6">
              
              {/* StarClan Astrolabe & Lunar Phase Containment Reticle */}
              <div className="absolute inset-0 flex items-center justify-center pointer-events-none z-0 overflow-hidden">
                <svg className={`w-[540px] h-[540px] sm:w-[700px] sm:h-[700px] transition-all duration-1000 ${
                  craftState === 'processing' ? 'opacity-45 scale-105' : 
                  craftState === 'success' && craftedResult?.grade === 'F' ? 'opacity-55 scale-105 text-red-500' :
                  craftState === 'success' ? 'opacity-55 scale-110 text-amber-300' :
                  craftState === 'error' ? 'opacity-45 scale-95 text-red-500' :
                  `opacity-25 ${ACTIONS[selectedAction].color}`
                }`} viewBox="0 0 600 600" fill="none">
                  <g className={`origin-center ${craftState === 'processing' ? 'animate-[spinFast_4s_linear_infinite]' : 'animate-[spinSlow_45s_linear_infinite]'}`}>
                    <circle cx="300" cy="300" r="280" stroke="currentColor" strokeWidth="1" strokeDasharray="4 10" />
                    <circle cx="300" cy="300" r="264" stroke="currentColor" strokeWidth="1.5" strokeDasharray="90 35 12 35" opacity="0.65" />
                    <polygon points="300,12 305,28 320,30 305,34 300,48 295,34 280,30 295,28" fill="currentColor" opacity="0.5" />
                    <polygon points="300,588 305,572 320,570 305,566 300,552 295,566 280,570 295,572" fill="currentColor" opacity="0.5" />
                  </g>
                  <g className={`origin-center ${craftState === 'processing' ? 'animate-[spinReverse_3s_linear_infinite]' : 'animate-[spinReverse_30s_linear_infinite]'}`}>
                    <circle cx="300" cy="300" r="198" stroke="currentColor" strokeWidth="1" strokeDasharray="2 8" opacity="0.8" />
                    <polygon points="300,95 478,198 478,402 300,505 122,402 122,198" stroke="currentColor" strokeWidth="0.8" opacity="0.4" />
                    <polygon points="300,505 478,402 478,198 300,95 122,198 122,402" stroke="currentColor" strokeWidth="0.5" strokeDasharray="6 6" opacity="0.3" />
                  </g>
                  <line x1="300" y1="10" x2="300" y2="50" stroke="currentColor" strokeWidth="1" opacity="0.5" />
                  <line x1="300" y1="550" x2="300" y2="590" stroke="currentColor" strokeWidth="1" opacity="0.5" />
                  <line x1="10" y1="300" x2="50" y2="300" stroke="currentColor" strokeWidth="1" opacity="0.5" />
                  <line x1="550" y1="300" x2="590" y2="300" stroke="currentColor" strokeWidth="1" opacity="0.5" />
                </svg>
                <div className="absolute flex items-center justify-center opacity-[0.035] mix-blend-screen">
                  {getIcon(ACTIONS[selectedAction].icon, `w-[420px] h-[420px] ${ACTIONS[selectedAction].color}`)}
                </div>
              </div>

              {/* Central Synthesis UI */}
              <div className={`w-full max-w-5xl rounded-[2.5rem] p-3 sm:p-7 relative z-10 flex flex-col items-center transition-all duration-700 ease-in-out ${
                craftState === 'processing' ? 'scale-[0.98]' : 
                craftState === 'error' ? 'animate-shake' : 'scale-100'
              }`}>
                
                {/* Protocol Header & Discovery Counter */}
                <div className="flex w-full justify-between items-start mb-4 sm:mb-8 z-20 gap-4">
                  <div className="flex flex-col">
                    <div className="flex flex-wrap items-center gap-2.5">
                      <h2 className="text-sm sm:text-xl font-black text-white tracking-[0.22em] uppercase flex items-center gap-2.5 drop-shadow-lg">
                        <span className={`w-2.5 h-2.5 rounded-full ${ACTIONS[selectedAction].bg.replace('/80','')} border border-white/50 animate-pulse shadow-[0_0_12px_currentColor]`}></span>
                        {ACTIONS[selectedAction].name}
                      </h2>
                      <span className="px-2.5 py-0.5 rounded-full bg-slate-900/90 border border-white/10 text-[9px] font-bold tracking-widest uppercase text-emerald-300">
                        {protocolStats.discovered}/{protocolStats.total} Formulas Known
                      </span>
                    </div>
                    <p className="text-[10px] sm:text-xs text-slate-300/85 font-mono mt-1.5 max-w-xl border-l-2 border-white/20 pl-3.5 leading-relaxed">
                      {ACTIONS[selectedAction].desc}
                    </p>
                  </div>
                  <button 
                    onClick={clearBench}
                    disabled={activeIngredientsCount === 0 || craftState !== 'idle'}
                    className={`text-[9px] sm:text-[10px] font-bold uppercase tracking-[0.2em] flex items-center gap-2 transition-all px-3.5 py-2.5 rounded-xl border backdrop-blur-md flex-shrink-0 ${
                      activeIngredientsCount > 0 && craftState === 'idle' 
                        ? 'text-red-300 border-red-500/40 bg-red-950/45 hover:bg-red-900/65 hover:border-red-400 hover:shadow-[0_0_25px_rgba(239,68,68,0.25)]' 
                        : 'text-slate-600 border-white/5 bg-slate-900/30 cursor-not-allowed opacity-50'
                    }`}
                  >
                    <Eraser className="w-3.5 h-3.5" /> Clear
                  </button>
                </div>

                {/* MEDICINE CAT INSTINCTS BANNER (WHEN ENABLED & MORTAR HAS ITEMS) */}
                {healerInstincts && mortarInstincts && (
                  <div className="w-full max-w-3xl mb-4 px-4 py-2 rounded-xl bg-slate-950/85 border border-amber-400/30 backdrop-blur-md flex flex-wrap items-center justify-between gap-2 text-[10px] sm:text-xs z-20">
                    <div className="flex items-center gap-2">
                      <Lightbulb className="w-4 h-4 text-amber-300 flex-shrink-0" />
                      {mortarInstincts.exactMatchId ? (
                        discoveredItems.includes(mortarInstincts.exactMatchId) ? (
                          <span className="text-emerald-300 font-bold">
                            Known Formula Ready: <span className="text-white underline">{ITEMS[mortarInstincts.exactMatchId].name}</span> (Grade {ITEMS[mortarInstincts.exactMatchId].grade})
                          </span>
                        ) : (
                          <span className="text-amber-200 font-bold animate-pulse">
                            StarClan Spark! These exact specimens will synthesize an undiscovered formula under <span className="underline">{ACTIONS[selectedAction].name}</span>!
                          </span>
                        )
                      ) : mortarInstincts.exactProtocols.length > 0 ? (
                        <span className="text-amber-200">
                          Resonance detected! Try switching protocol to{' '}
                          <span className="font-bold text-white uppercase">
                            {mortarInstincts.exactProtocols.map(p => ACTIONS[p].name).join(' or ')}
                          </span>.
                        </span>
                      ) : mortarInstincts.totalCompatible > 0 ? (
                        <span className="text-slate-300">
                          Compatible base: <span className="text-emerald-300 font-bold">{mortarInstincts.totalCompatible}</span> formula{mortarInstincts.totalCompatible > 1 ? 's' : ''} use these ingredients ({mortarInstincts.undiscoveredPaths} undiscovered). Try adding another herb or binder!
                        </span>
                      ) : (
                        <span className="text-slate-400">
                          No known natural synergy between this exact combination of specimens.
                        </span>
                      )}
                    </div>
                  </div>
                )}

                {/* 4 BOTANICAL MORTAR SLOTS */}
                <div className="relative w-full flex flex-col items-center justify-center z-20">
                  
                  <div className="flex flex-wrap md:flex-nowrap gap-3.5 sm:gap-5 w-full max-w-3xl justify-center relative z-20">
                    {[0, 1, 2, 3].map(slotIdx => {
                      const itemId = bench[slotIdx];
                      const item = itemId ? ITEMS[itemId] : null;
                      const gradeStyle = item ? (GRADE_META[item.grade] || GRADE_META.C) : null;
                      
                      return (
                        <div key={slotIdx} className={`h-32 w-[46%] md:h-40 md:w-44 rounded-2xl border flex flex-col items-center justify-center relative transition-all duration-500 backdrop-blur-xl z-10 ${
                          item 
                            ? `${item.bg.replace('/50','/85')} ${item.border} shadow-[0_15px_35px_rgba(0,0,0,0.65),inset_0_1px_1px_rgba(255,255,255,0.22)] scale-100` 
                            : 'border-white/10 bg-slate-900/40 border-dashed hover:border-white/25 hover:bg-slate-900/60 scale-[0.97] opacity-80'
                          } ${craftState === 'processing' && item ? 'animate-pulse scale-95 ring-2 ring-white/40' : ''}`}
                        >
                          {/* HUD Corner Ticks */}
                          <span className={`absolute top-2 left-2 w-2 h-2 border-t border-l transition-colors ${item ? 'border-white/45' : 'border-white/15'}`}></span>
                          <span className={`absolute top-2 right-2 w-2 h-2 border-t border-r transition-colors ${item ? 'border-white/45' : 'border-white/15'}`}></span>
                          <span className={`absolute bottom-2 left-2 w-2 h-2 border-b border-l transition-colors ${item ? 'border-white/45' : 'border-white/15'}`}></span>
                          <span className={`absolute bottom-2 right-2 w-2 h-2 border-b border-r transition-colors ${item ? 'border-white/45' : 'border-white/15'}`}></span>

                          {item ? (
                            <div className="flex flex-col items-center animate-in zoom-in-95 duration-300 w-full h-full justify-center p-3 relative group">
                              <span className={`absolute top-2.5 left-2.5 px-1.5 py-0.5 rounded text-[8px] font-black border ${gradeStyle.badge}`}>
                                {gradeStyle.short}
                              </span>

                              <div className={`absolute w-16 h-16 rounded-full ${item.bg} blur-xl opacity-85 pointer-events-none`}></div>

                              <div className={`p-3 rounded-xl bg-slate-950/80 mb-2 shadow-[inset_0_2px_6px_rgba(0,0,0,0.85)] border border-white/15 relative z-10 transition-transform duration-300 group-hover:scale-110 animate-[floatItem_3.5s_ease-in-out_infinite]`}>
                                 {getIcon(item.icon, `w-6 h-6 sm:w-7 sm:h-7 ${item.color} drop-shadow-[0_0_8px_rgba(255,255,255,0.25)]`)}
                              </div>
                              <span className="text-[9px] font-bold text-white text-center leading-tight uppercase tracking-[0.14em] relative z-10 px-1 drop-shadow-md line-clamp-2">{item.name}</span>
                              
                              <div className="hidden md:block absolute -bottom-1.5 left-1/2 -translate-x-1/2 w-3 h-3 rounded-full bg-slate-950 border-2 border-white/70 shadow-[0_0_10px_#fff]"></div>

                              {craftState === 'idle' && (
                                <button 
                                  onClick={() => handleRemoveFromBench(slotIdx)}
                                  title="Remove Specimen"
                                  className="absolute -top-2.5 -right-2.5 bg-red-950 border border-red-400/70 text-red-200 rounded-full p-1.5 opacity-95 sm:opacity-0 group-hover:opacity-100 transition-all shadow-xl z-20 hover:bg-red-800 hover:text-white hover:scale-110"
                                >
                                  <Cross className="w-3.5 h-3.5 rotate-45" />
                                </button>
                              )}
                            </div>
                          ) : (
                            <div className="flex flex-col items-center text-slate-600/50">
                               <Leaf className="w-5 h-5 mb-1.5 opacity-30" />
                               <span className="text-[8px] font-bold uppercase tracking-[0.28em]">Vessel 0{slotIdx + 1}</span>
                            </div>
                          )}
                        </div>
                      );
                    })}
                  </div>

                  {/* DYNAMIC PLASMA & SAP ENERGY CONDUITS */}
                  <div className="w-full max-w-3xl h-14 sm:h-18 hidden md:block relative pointer-events-none z-10 -my-1">
                    <svg viewBox="0 0 800 160" preserveAspectRatio="none" className="w-full h-full overflow-visible">
                      <defs>
                        <filter id="plasmaGlow" x="-20%" y="-20%" width="140%" height="140%">
                          <feGaussianBlur stdDeviation="4" result="blur" />
                          <feComposite in="SourceGraphic" in2="blur" operator="over" />
                        </filter>
                      </defs>
                      {conduitPaths.map((d, idx) => {
                        const isSlotFilled = bench[idx] !== null;
                        return (
                          <g key={idx}>
                            <path d={d} fill="none" stroke="rgba(255,255,255,0.08)" strokeWidth="3" />
                            {isSlotFilled && (
                              <>
                                <path 
                                  d={d} 
                                  fill="none" 
                                  stroke={ACTIONS[selectedAction].stroke} 
                                  strokeWidth={craftState === 'processing' ? '4.5' : '2.5'}
                                  opacity="0.7"
                                  filter="url(#plasmaGlow)"
                                />
                                <path 
                                  d={d} 
                                  fill="none" 
                                  stroke="#ffffff" 
                                  strokeWidth={craftState === 'processing' ? '3' : '2'}
                                  strokeDasharray="10 18"
                                  className={craftState === 'processing' ? 'animate-[dashFlow_0.45s_linear_infinite]' : 'animate-[dashFlow_1.6s_linear_infinite]'}
                                />
                              </>
                            )}
                          </g>
                        );
                      })}
                      <circle 
                        cx="400" 
                        cy="156" 
                        r={activeIngredientsCount > 0 ? "6" : "4"} 
                        fill={activeIngredientsCount > 0 ? ACTIONS[selectedAction].stroke : "#1e293b"} 
                        filter={activeIngredientsCount > 0 ? "url(#plasmaGlow)" : undefined}
                      />
                    </svg>
                  </div>

                  {/* SYNTHESIZE ACTION CORE */}
                  <div className="relative w-full max-w-md mt-5 md:mt-0 z-20">
                    <button
                      onClick={handleCraft}
                      disabled={activeIngredientsCount === 0 || craftState !== 'idle'}
                      className={`w-full py-4 sm:py-5 rounded-2xl font-black text-xs sm:text-sm tracking-[0.35em] uppercase transition-all duration-500 flex items-center justify-center gap-3.5 border-2 relative overflow-hidden group ${
                        activeIngredientsCount > 0 && craftState === 'idle'
                          ? `bg-gradient-to-b from-slate-900 to-slate-950 ${ACTIONS[selectedAction].border} text-white shadow-[0_15px_50px_rgba(0,0,0,0.85),inset_0_1px_1px_rgba(255,255,255,0.22)] hover:-translate-y-1 hover:brightness-110` 
                          : craftState === 'processing'
                          ? `bg-slate-950 ${ACTIONS[selectedAction].border} text-white scale-[0.98] shadow-[inset_0_0_30px_rgba(0,0,0,0.9)]`
                          : craftState === 'success' && craftedResult?.grade === 'F'
                          ? 'bg-red-950/95 border-red-400 text-red-100 shadow-[0_0_70px_rgba(239,68,68,0.7)] scale-105'
                          : craftState === 'success'
                          ? 'bg-emerald-900/95 border-amber-300 text-emerald-50 shadow-[0_0_70px_rgba(52,211,153,0.65)] scale-105'
                          : craftState === 'error'
                          ? 'bg-red-900/90 border-red-500 text-red-100 shadow-[0_0_70px_rgba(239,68,68,0.6)] scale-95'
                          : 'bg-slate-950/50 border-white/[0.06] text-slate-700 cursor-not-allowed'
                      }`}
                    >
                      {activeIngredientsCount > 0 && craftState === 'idle' && (
                        <>
                          <div className={`absolute inset-0 opacity-25 group-hover:opacity-45 transition-opacity ${ACTIONS[selectedAction].bg}`}></div>
                          <div className="absolute top-0 left-6 right-6 h-[1px] bg-gradient-to-r from-transparent via-white/50 to-transparent"></div>
                        </>
                      )}
                      
                      {craftState === 'processing' && (
                        <div className="absolute inset-0 overflow-hidden">
                          <div className={`w-full h-full opacity-50 animate-pulse ${ACTIONS[selectedAction].bg}`}></div>
                          <div className="absolute top-0 left-0 h-full w-[35%] bg-gradient-to-r from-transparent via-white/30 to-transparent skew-x-[-20deg] animate-[slide_1.1s_infinite_linear]"></div>
                        </div>
                      )}

                      <div className="relative z-10 flex items-center gap-3.5 drop-shadow-md">
                        {craftState === 'idle' && <Play className={`w-5 h-5 transition-transform duration-300 group-hover:scale-110 ${activeIngredientsCount > 0 ? ACTIONS[selectedAction].color : ''}`} />}
                        {craftState === 'processing' && <Activity className="w-5 h-5 animate-spin text-white" />}
                        {craftState === 'success' && (craftedResult?.grade === 'F' ? <Skull className="w-5 h-5 text-red-300" /> : <CheckCircle2 className="w-5 h-5 text-amber-300" />)}
                        {craftState === 'error' && <ZapOff className="w-5 h-5 text-red-300" />}
                        
                        <span>
                          {craftState === 'idle' ? 'Prepare Remedy' : 
                           craftState === 'processing' ? 'Compounding...' :
                           craftState === 'success' ? (craftedResult?.grade === 'F' ? 'Toxin Synthesized' : 'Remedy Complete') : 'Inert Mixture'}
                        </span>
                      </div>
                    </button>
                    
                    {activeIngredientsCount > 0 && craftState === 'idle' && (
                       <div className={`absolute -bottom-6 left-1/2 -translate-x-1/2 w-[85%] h-12 ${ACTIONS[selectedAction].theme.core} blur-2xl z-0 pointer-events-none animate-pulse`}></div>
                    )}
                  </div>

                  {/* HOLOGRAPHIC YIELD SHOWCASE */}
                  {craftState === 'success' && craftedResult && (
                    <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 z-50 animate-in zoom-in-90 duration-500 drop-shadow-2xl w-[92%] max-w-sm">
                      <div className={`absolute inset-0 rounded-3xl border-2 animate-ping pointer-events-none ${craftedResult.grade === 'F' ? 'border-red-500/70' : 'border-amber-300/70'}`}></div>
                      
                      <div className={`p-7 sm:p-8 rounded-3xl ${craftedResult.bg.replace('/60','/95')} ${craftedResult.border} border-2 backdrop-blur-2xl flex flex-col items-center shadow-[0_0_120px_rgba(16,185,129,0.55),inset_0_1px_1px_rgba(255,255,255,0.3)] relative overflow-hidden`}>
                        <div className="absolute inset-0 bg-[radial-gradient(circle_at_top,rgba(255,255,255,0.2),transparent_70%)] pointer-events-none"></div>
                        
                        <div className="flex items-center gap-2 mb-4 relative z-10">
                          <span className={`px-3 py-1 rounded-lg border text-[10px] font-black tracking-widest uppercase ${GRADE_META[craftedResult.grade].badge}`}>
                            Grade {craftedResult.grade}
                          </span>
                          <span className={`px-2.5 py-1 rounded-lg border text-[9px] font-bold tracking-widest uppercase ${CANON_META[craftedResult.canonRank].color}`}>
                            {craftedResult.canonRank}
                          </span>
                        </div>

                        <div className="w-20 h-20 sm:w-24 sm:h-24 rounded-2xl bg-slate-950/90 flex items-center justify-center border border-white/25 mb-4 shadow-[0_10px_30px_rgba(0,0,0,0.7)] relative overflow-hidden">
                           <div className="absolute inset-0 bg-emerald-400/10 animate-pulse"></div>
                           {getIcon(craftedResult.icon, `w-11 h-11 sm:w-12 sm:h-12 ${craftedResult.color} drop-shadow-[0_0_15px_rgba(255,255,255,0.4)] relative z-10`)}
                        </div>

                        <h3 className="text-lg sm:text-xl font-black text-white tracking-[0.14em] uppercase mb-1.5 text-center drop-shadow-md relative z-10">
                          {craftedResult.name}
                        </h3>
                        <span className="text-[10px] text-emerald-300 font-bold uppercase tracking-wider mb-2.5 text-center relative z-10">
                          {craftedResult.treats}
                        </span>
                        <p className="text-[10px] text-slate-200 text-center font-mono leading-relaxed bg-slate-950/80 px-3.5 py-2 rounded-xl border border-white/10 relative z-10">
                          {craftedResult.potencyNote}
                        </p>
                      </div>
                    </div>
                  )}

                </div>
              </div>
            </div>
            
            {/* LIVE SPECIMEN TELEMETRY & PLAIN-ENGLISH GUIDE FOOTER */}
            {inspectedItem && ITEMS[inspectedItem] && activeTab === 'lab' && (
               <div className="px-4 py-3 sm:px-6 sm:py-3.5 bg-slate-950/95 border-t border-white/[0.1] backdrop-blur-2xl flex items-center justify-between gap-4 animate-in slide-in-from-bottom-2 shadow-[0_-15px_40px_rgba(0,0,0,0.6)] z-40">
                  <div className="flex items-center gap-3.5 min-w-0">
                    <div className={`p-2.5 rounded-xl ${ITEMS[inspectedItem].bg} border ${ITEMS[inspectedItem].border} flex-shrink-0 shadow-inner relative`}>
                       {getIcon(ITEMS[inspectedItem].icon, `w-5 h-5 sm:w-6 sm:h-6 ${ITEMS[inspectedItem].color}`)}
                    </div>
                    <div className="min-w-0">
                      <div className="flex flex-wrap items-center gap-2 mb-1">
                        <h4 className="text-xs sm:text-sm font-bold text-white uppercase tracking-[0.14em] leading-none truncate">
                          {ITEMS[inspectedItem].name}
                        </h4>
                        <span className={`px-2 py-0.5 rounded text-[9px] font-black uppercase tracking-wider border ${GRADE_META[ITEMS[inspectedItem].grade].badge}`}>
                          Grade {ITEMS[inspectedItem].grade}
                        </span>
                        <span className={`hidden sm:inline-block px-2 py-0.5 rounded text-[9px] font-bold uppercase tracking-wider border ${CANON_META[ITEMS[inspectedItem].canonRank].color}`}>
                          {ITEMS[inspectedItem].canonRank}
                        </span>
                        <span className="hidden lg:inline-block text-[10px] text-emerald-300 font-bold">
                          • Treats: {ITEMS[inspectedItem].treats}
                        </span>
                      </div>
                      <p className="text-[10px] sm:text-xs text-slate-300 line-clamp-1 font-sans">
                        {ITEMS[inspectedItem].summary}
                      </p>
                    </div>
                  </div>
                  <button
                    onClick={() => openDossier(inspectedItem)}
                    className="flex-shrink-0 px-3.5 py-2 rounded-xl bg-emerald-950/80 hover:bg-emerald-900 border border-emerald-400/45 text-emerald-200 text-[10px] font-bold uppercase tracking-widest flex items-center gap-2 transition-all shadow-lg"
                  >
                    <BookOpen className="w-3.5 h-3.5" />
                    <span className="hidden sm:inline">Read Guide</span>
                  </button>
               </div>
            )}
          </div>
        </div>

        {/* ===================================================================
            TAB 2: HERBAL PHARMACOPEIA & TERRITORY CODEX
           =================================================================== */}
        <div className={`absolute inset-0 flex bg-slate-950/90 transition-opacity duration-500 backdrop-blur-md ${activeTab === 'index' ? 'opacity-100 z-10' : 'opacity-0 pointer-events-none'}`}>
          
          <div className="flex-1 overflow-y-auto p-4 sm:p-8 lg:p-12 custom-scrollbar relative z-10">
            <div className="max-w-7xl mx-auto pb-24">
              
              {/* Codex Header */}
              <div className="mb-10 sm:mb-12 flex flex-col lg:flex-row items-start lg:items-center justify-between gap-8 bg-gradient-to-br from-slate-900/85 to-slate-950/95 p-7 sm:p-10 rounded-[2rem] border border-white/10 shadow-[0_20px_60px_rgba(0,0,0,0.65)] backdrop-blur-2xl relative overflow-hidden">
                <div className="absolute top-0 right-0 w-[500px] h-[500px] bg-emerald-500/10 rounded-full blur-[120px] pointer-events-none -translate-y-1/2 translate-x-1/3"></div>
                <div className="absolute top-0 left-0 w-full h-[1px] bg-gradient-to-r from-emerald-400/50 via-white/10 to-transparent"></div>
                
                <div className="relative z-10">
                  <h2 className="text-2xl sm:text-4xl lg:text-5xl font-black text-white mb-4 flex items-center gap-4 tracking-[0.15em] uppercase drop-shadow-lg">
                    <BookOpen className="w-9 h-9 sm:w-11 sm:h-11 text-emerald-400 drop-shadow-[0_0_25px_rgba(16,185,129,0.5)]" /> Medicine Cat Codex
                  </h2>
                  <p className="text-slate-300/90 text-xs sm:text-sm max-w-2xl leading-relaxed font-sans border-l-2 border-emerald-400/50 pl-5">
                    Click any discovered herb, salve, draught, or poison below to read a plain-English medical breakdown—including what illnesses it treats, where it grows across the territories, its <span className="text-amber-300 font-bold">S–F Efficacy Grade</span>, and its <span className="text-emerald-300 font-bold">Clan Canon Status</span>.
                  </p>
                </div>
                <div className="bg-slate-950/95 p-6 rounded-2xl border border-emerald-400/25 text-center w-full lg:w-auto lg:min-w-[230px] shadow-[inset_0_2px_15px_rgba(0,0,0,0.85)] relative z-10 backdrop-blur-2xl">
                  <div className="text-5xl sm:text-6xl font-black text-emerald-400 mb-2 font-sans tracking-tighter drop-shadow-[0_0_35px_rgba(16,185,129,0.45)]">
                    {discoveredItems.length}<span className="text-2xl text-slate-600">/{Object.keys(ITEMS).length}</span>
                  </div>
                  <div className="text-slate-400 text-[10px] uppercase tracking-[0.28em] font-bold flex items-center justify-center gap-2">
                    <CheckCircle2 className="w-3.5 h-3.5 text-emerald-400" /> Entries Unlocked
                  </div>
                </div>
              </div>

              {/* Territory Atlas & Search Bar in Codex */}
              <div className="mb-10 space-y-3 bg-slate-900/65 p-4 rounded-2xl border border-white/10">
                <div className="relative max-w-md">
                  <Search className="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" />
                  <input
                    type="text"
                    value={searchQuery}
                    onChange={(e) => setSearchQuery(e.target.value)}
                    placeholder="Filter Codex by herb, illness, or effect..."
                    className="w-full bg-slate-950/90 border border-white/10 rounded-xl pl-9 pr-8 py-2 text-xs text-slate-200 placeholder:text-slate-500 focus:outline-none focus:border-emerald-400/50"
                  />
                  {searchQuery && (
                    <button
                      onClick={() => setSearchQuery('')}
                      className="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white text-sm"
                    >
                      ×
                    </button>
                  )}
                </div>

                <div className="flex flex-wrap items-center gap-1.5">
                  <span className="text-[10px] font-bold uppercase tracking-widest text-emerald-400 flex items-center gap-1.5 mr-2">
                    <Map className="w-3.5 h-3.5" /> Territory:
                  </span>
                  {TERRITORIES.map(terr => (
                    <button
                      key={terr}
                      onClick={() => setTerritoryFilter(terr)}
                      className={`px-2.5 py-1.5 rounded-lg text-[9px] sm:text-[10px] font-bold uppercase tracking-wider border transition-all ${
                        territoryFilter === terr
                          ? 'bg-emerald-950/80 text-emerald-200 border-emerald-400/50 shadow-[0_0_15px_rgba(16,185,129,0.25)]'
                          : 'bg-slate-950/60 text-slate-400 border-white/5 hover:text-white hover:border-white/20'
                      }`}
                    >
                      {terr}
                    </button>
                  ))}
                </div>
              </div>

              {/* Codex Categories */}
              {CATEGORIES.map(category => {
                const itemsOfType = Object.keys(ITEMS).filter(id => 
                  ITEMS[id].category === category && 
                  matchesTerritory(ITEMS[id], territoryFilter) &&
                  (!searchQuery.trim() || !discoveredItems.includes(id) ? (!searchQuery.trim()) : matchesSearch(ITEMS[id], searchQuery))
                );
                if (itemsOfType.length === 0) return null;
                
                return (
                  <div key={category} className="mb-14">
                    <h3 className="text-base sm:text-xl font-bold text-slate-200 mb-6 flex items-center gap-4 border-b border-white/10 pb-4 uppercase tracking-[0.18em]">
                      <div className="p-2.5 bg-slate-900 rounded-xl border border-white/10 shadow-[inset_0_1px_0_rgba(255,255,255,0.1)]">
                        {category === 'HERB' ? <Leaf className="text-emerald-400 w-5 h-5"/> : 
                         category === 'BASE' ? <Network className="text-slate-300 w-5 h-5"/> : 
                         category === 'TOXIN' ? <Skull className="text-red-400 w-5 h-5"/> :
                         category === 'JUICE' ? <Droplet className="text-amber-400 w-5 h-5"/> :
                         category === 'DRAUGHT' ? <Coffee className="text-cyan-400 w-5 h-5"/> :
                         <ShieldPlus className="text-purple-400 w-5 h-5" />}
                      </div>
                      
                      <span className="bg-clip-text text-transparent bg-gradient-to-r from-white to-slate-400 drop-shadow-sm">
                        {category === 'HERB' ? 'Class I: Wild Clan Herbs & Roots' : 
                         category === 'BASE' ? 'Class II: Carriers, Silk & Tools' : 
                         category === 'TOXIN' ? 'Class III: Forbidden & Lethal Toxins' :
                         category === 'JUICE' ? 'Class IV: Expressed Juices & Pulps' :
                         category === 'DRAUGHT' ? 'Class V: Steeped Draughts & Elixirs' :
                         'Class VI: Salves, Dressings & Splints'}
                      </span>
                        
                      <span className="text-[10px] font-bold text-emerald-400/90 bg-slate-900/90 px-3.5 py-1.5 rounded-lg border border-white/10 ml-auto shadow-inner tracking-widest font-mono">
                        {itemsOfType.filter(id => discoveredItems.includes(id)).length} / {itemsOfType.length}
                      </span>
                    </h3>
                    
                    <div className="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 xl:grid-cols-6 gap-4">
                      {itemsOfType.map(id => {
                        const isDiscovered = discoveredItems.includes(id);
                        const item = ITEMS[id];
                        const gradeStyle = GRADE_META[item.grade] || GRADE_META.C;
                        return (
                          <div 
                            key={id} 
                            onClick={() => isDiscovered && setInspectedItem(id)}
                            className={`p-4 rounded-2xl border transition-all duration-300 flex flex-col items-center text-center relative overflow-hidden group ${
                              isDiscovered 
                                ? `border-white/10 bg-gradient-to-b from-slate-900/85 to-slate-950/95 hover:border-emerald-400/50 hover:shadow-[0_15px_35px_rgba(16,185,129,0.2)] cursor-pointer hover:-translate-y-1.5` 
                                : 'border-white/[0.04] bg-slate-950/50 opacity-45 grayscale cursor-not-allowed'
                            }`}
                          >
                            {isDiscovered && <div className="absolute inset-0 bg-gradient-to-b from-white/[0.06] to-transparent opacity-0 group-hover:opacity-100 transition-opacity"></div>}
                            
                            {isDiscovered && (
                              <span className={`absolute top-2.5 right-2.5 w-6 h-6 rounded-lg border text-[10px] font-black flex items-center justify-center ${gradeStyle.badge}`}>
                                {gradeStyle.short}
                              </span>
                            )}
                            
                            <div className={`w-14 h-14 rounded-2xl flex items-center justify-center mb-3 mt-1 border shadow-[inset_0_1px_1px_rgba(255,255,255,0.15)] transition-transform group-hover:scale-110 duration-300 relative ${
                              isDiscovered ? `${item.bg} border-white/15` : 'bg-slate-950 border-white/5'
                            }`}>
                              {isDiscovered ? getIcon(item.icon, `w-7 h-7 ${item.color} drop-shadow-md relative z-10`) : <Lock className="w-6 h-6 text-slate-700" />}
                            </div>
                            
                            <h4 className="font-bold text-[10px] sm:text-xs uppercase tracking-[0.1em] text-slate-100 mb-1 leading-tight group-hover:text-white transition-colors line-clamp-2">
                              {isDiscovered ? item.name : 'Undiscovered Formula'}
                            </h4>

                            {isDiscovered && (
                              <>
                                <p className="text-[9px] text-emerald-300/85 line-clamp-1 font-sans mb-2">
                                  {item.treats}
                                </p>
                                <span className="text-[8px] text-slate-400 flex items-center gap-1 mt-auto pt-1.5 border-t border-white/[0.06] w-full justify-center truncate">
                                  <Map className="w-2.5 h-2.5 text-emerald-400 flex-shrink-0" />
                                  <span className="truncate">{item.territory}</span>
                                </span>
                              </>
                            )}
                          </div>
                        );
                      })}
                    </div>
                  </div>
                );
              })}
            </div>
          </div>

          {/* =================================================================
              SLIDE-OUT DOSSIER DRAWER (CLEAR CLINICAL GUIDE, GRADES & FORMULAS)
             ================================================================= */}
          {activeTab === 'index' && inspectedItem && ITEMS[inspectedItem] && (
            <>
              <div className="absolute inset-0 bg-black/70 backdrop-blur-md z-40 lg:hidden" onClick={() => setInspectedItem(null)}></div>
              
              <div className="absolute top-0 right-0 h-full w-full sm:w-[500px] lg:w-[580px] bg-slate-950/98 border-l border-white/15 flex flex-col shadow-[-40px_0_90px_rgba(0,0,0,0.95)] animate-in slide-in-from-right duration-300 z-50 backdrop-blur-2xl">
                
                <div className="p-5 sm:p-6 border-b border-white/10 bg-slate-900/90 flex justify-between items-center z-10 relative flex-shrink-0">
                  <div className="absolute bottom-0 left-0 w-full h-[1px] bg-gradient-to-r from-emerald-400/60 to-transparent"></div>
                  <h3 className="font-black text-slate-200 uppercase tracking-[0.22em] text-[10px] sm:text-xs flex items-center gap-2.5">
                     <Fingerprint className="w-4 h-4 text-emerald-400" /> Medicine Cat Field Guide
                  </h3>
                  <button onClick={() => setInspectedItem(null)} className="p-2 text-slate-400 hover:text-white bg-slate-950 rounded-xl border border-white/10 transition-colors hover:bg-red-950/60 hover:border-red-500/40 group">
                    <Cross className="w-4 h-4 rotate-45 group-hover:scale-110 transition-transform" />
                  </button>
                </div>
                
                <div className="flex-1 overflow-y-auto p-6 sm:p-8 custom-scrollbar relative space-y-6">
                  
                  {/* Specimen Header */}
                  <div className="flex flex-col items-center">
                    <div className={`w-26 h-26 sm:w-28 sm:h-28 rounded-[2rem] ${ITEMS[inspectedItem].bg} flex items-center justify-center mb-4 border border-white/20 shadow-[0_15px_50px_rgba(0,0,0,0.7),inset_0_1px_1px_rgba(255,255,255,0.25)] relative overflow-hidden`}>
                      <div className="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(255,255,255,0.16),transparent_70%)] pointer-events-none"></div>
                      <Hexagon className="absolute w-24 h-24 text-white/[0.06] animate-[spinSlow_20s_linear_infinite]" />
                      {getIcon(ITEMS[inspectedItem].icon, `w-13 h-13 sm:w-14 sm:h-14 ${ITEMS[inspectedItem].color} relative z-10 drop-shadow-[0_0_20px_rgba(255,255,255,0.25)]`)}
                    </div>
                    
                    <h2 className="text-2xl sm:text-3xl font-black text-white text-center mb-2.5 leading-tight tracking-[0.12em] uppercase drop-shadow-lg">
                      {ITEMS[inspectedItem].name}
                    </h2>

                    {/* Territory & Tag Pills */}
                    <div className="flex justify-center gap-2 flex-wrap">
                      <span className="px-3 py-1 rounded-lg bg-emerald-950/65 border border-emerald-500/35 text-[10px] text-emerald-300 font-bold uppercase tracking-wider flex items-center gap-1.5">
                        <Map className="w-3 h-3" /> {ITEMS[inspectedItem].territory}
                      </span>
                      {ITEMS[inspectedItem].tags.map(tag => (
                        <span key={tag} className="px-2.5 py-1 rounded-lg bg-slate-900 border border-white/10 text-[9px] text-slate-300 font-bold uppercase tracking-widest">
                          {tag}
                        </span>
                      ))}
                    </div>
                  </div>

                  {/* CLEAR "WHAT IT TREATS" CALLOUT */}
                  <div className={`p-4 rounded-xl border ${ITEMS[inspectedItem].grade === 'F' ? 'bg-red-950/50 border-red-500/50' : 'bg-emerald-950/35 border-emerald-500/35'}`}>
                    <span className="text-[9px] uppercase tracking-[0.22em] text-slate-400 font-bold block mb-1">
                      Primary Medical Use / Effect
                    </span>
                    <p className={`text-sm sm:text-base font-black tracking-wide font-sans ${ITEMS[inspectedItem].grade === 'F' ? 'text-red-300' : 'text-emerald-200'}`}>
                      {ITEMS[inspectedItem].treats}
                    </p>
                  </div>

                  {/* EFFICACY GRADING & CANON CLASSIFICATION CARD */}
                  {(() => {
                    const gradeInfo = GRADE_META[ITEMS[inspectedItem].grade] || GRADE_META.C;
                    const canonInfo = CANON_META[ITEMS[inspectedItem].canonRank] || CANON_META['CANON DEN'];
                    return (
                      <div className={`p-5 rounded-2xl border ${gradeInfo.border} ${gradeInfo.bg} shadow-inner space-y-4`}>
                        <div className="flex items-center gap-3.5">
                          <div className={`w-12 h-12 rounded-xl border-2 text-2xl font-black flex items-center justify-center flex-shrink-0 ${gradeInfo.badge}`}>
                            {gradeInfo.short}
                          </div>
                          <div className="flex-1 min-w-0">
                            <span className="text-[9px] uppercase tracking-widest text-slate-400 block">Efficacy Grade</span>
                            <span className={`text-xs sm:text-sm font-black uppercase tracking-wider block ${gradeInfo.text}`}>
                              {gradeInfo.label}
                            </span>
                            {/* Visual Efficacy Meter */}
                            <div className="w-full h-1.5 bg-slate-950 rounded-full overflow-hidden mt-2 border border-white/10">
                              <div 
                                className={`h-full bg-gradient-to-r ${gradeInfo.barColor} rounded-full transition-all duration-700`}
                                style={{ width: `${gradeInfo.score}%` }}
                              ></div>
                            </div>
                          </div>
                        </div>

                        {/* Potency Comparison Metric */}
                        <div className="bg-slate-950/85 p-3.5 rounded-xl border border-white/10">
                          <span className="text-[9px] uppercase tracking-widest text-slate-400 font-bold block mb-1">
                            How Well It Works
                          </span>
                          <p className="text-xs sm:text-sm font-bold text-white leading-relaxed font-sans">
                            {ITEMS[inspectedItem].potencyNote}
                          </p>
                          <p className="text-xs text-slate-300/85 mt-1.5 leading-relaxed font-sans">
                            {gradeInfo.desc}
                          </p>
                        </div>

                        {/* Canon vs. Advanced Classification */}
                        <div className="pt-1 border-t border-white/10">
                          <div className="flex items-center justify-between gap-2 mb-1">
                            <span className="text-[9px] uppercase tracking-widest text-slate-400 font-bold">Clan Tradition Rank</span>
                            <span className={`px-2.5 py-0.5 rounded-md border text-[9px] font-bold uppercase tracking-wider ${canonInfo.color}`}>
                              {ITEMS[inspectedItem].canonRank}
                            </span>
                          </div>
                          <p className="text-xs text-slate-300 leading-relaxed font-sans">
                            {canonInfo.desc}
                          </p>
                        </div>
                      </div>
                    );
                  })()}

                  {/* Plain-English Overview */}
                  <div>
                    <h4 className="text-[10px] uppercase tracking-[0.22em] text-slate-300 font-bold mb-2 flex items-center gap-2">
                      <Database className="w-3.5 h-3.5 text-emerald-400"/> What It Is &amp; How It’s Used
                    </h4>
                    <p className="text-slate-100 text-xs sm:text-sm leading-relaxed bg-slate-900/75 p-4.5 rounded-xl border border-white/[0.08] font-sans">
                      {ITEMS[inspectedItem].summary}
                    </p>
                  </div>
                  
                  {/* Realistic Science & Medicine Cat Lore */}
                  {ITEMS[inspectedItem].lore && (
                    <div>
                      <h4 className="text-[10px] uppercase tracking-[0.22em] text-emerald-400 font-bold mb-2 flex items-center gap-2">
                        <Microscope className="w-3.5 h-3.5" /> Why It Works (Realism &amp; Lore)
                      </h4>
                      <p className="text-emerald-100/95 text-xs sm:text-sm leading-relaxed bg-emerald-950/35 p-4.5 rounded-xl border border-emerald-500/30 font-sans relative overflow-hidden">
                        <span className="absolute top-0 left-0 w-1 h-full bg-emerald-400"></span>
                        {ITEMS[inspectedItem].lore}
                      </p>
                    </div>
                  )}

                  {/* Warnings / Toxicity */}
                  {ITEMS[inspectedItem].warning && (
                    <div>
                      <h4 className="text-[10px] uppercase tracking-[0.22em] text-red-400 font-bold mb-2 flex items-center gap-2">
                        <AlertTriangle className="w-3.5 h-3.5" /> Safety &amp; Hazard Warning
                      </h4>
                      <p className="text-red-100 text-xs sm:text-sm leading-relaxed bg-red-950/45 p-4.5 rounded-xl border border-red-500/50 font-sans font-semibold relative overflow-hidden">
                        <span className="absolute top-0 left-0 w-1 h-full bg-red-500"></span>
                        {ITEMS[inspectedItem].warning}
                      </p>
                    </div>
                  )}

                  {/* How to Prepare This Item */}
                  {Object.entries(RECIPES).some(([_, result]) => result === inspectedItem) && (
                    <div>
                      <h4 className="text-[10px] uppercase tracking-[0.22em] text-cyan-400 font-bold mb-3 flex items-center gap-2">
                        <Dna className="w-3.5 h-3.5"/> How to Prepare This Remedy
                      </h4>
                      
                      {Object.entries(RECIPES).filter(([_, result]) => result === inspectedItem).map(([key]) => {
                        const [actionStr, ingredientsStr] = key.split('|');
                        const ingredients = ingredientsStr.split(',');
                        const actionObj = ACTIONS[actionStr];

                        return (
                          <div key={key} className="bg-slate-900/85 p-4.5 rounded-2xl border border-white/10 shadow-[0_10px_35px_rgba(0,0,0,0.5)]">
                            <div className="flex items-center justify-between mb-3.5 text-[10px] font-bold text-slate-200 uppercase tracking-[0.16em] border-b border-white/10 pb-3">
                               <div className="flex items-center gap-3">
                                 <div className={`p-2 rounded-lg ${actionObj.bg} border ${actionObj.border}`}>{getIcon(actionObj.icon, `w-4 h-4 ${actionObj.color}`)}</div>
                                 <div>
                                   <span className="text-slate-400 block text-[8px]">Preparation Method</span>
                                   <span>{actionObj.name}</span>
                                 </div>
                               </div>
                            </div>
                            <div className="space-y-2">
                              {ingredients.map((reqId, idx) => (
                                <button
                                  key={idx}
                                  type="button"
                                  onClick={() => discoveredItems.includes(reqId) && setInspectedItem(reqId)}
                                  className="w-full flex items-center justify-between gap-3 bg-slate-950/90 p-3 rounded-xl border border-white/[0.08] group hover:border-emerald-400/40 transition-colors text-left"
                                >
                                  <div className="flex items-center gap-3">
                                    <div className={`w-9 h-9 rounded-lg ${ITEMS[reqId].bg} flex items-center justify-center border border-white/10 flex-shrink-0`}>
                                      {getIcon(ITEMS[reqId].icon, `w-4.5 h-4.5 ${ITEMS[reqId].color}`)}
                                    </div>
                                    <div>
                                      <span className="text-[10px] sm:text-xs font-bold text-slate-100 block tracking-wider uppercase group-hover:text-emerald-300 transition-colors">
                                        {ITEMS[reqId].name}
                                      </span>
                                      <span className="text-[8.5px] text-slate-400 uppercase tracking-wider block">
                                        {ITEMS[reqId].territory} • Grade {ITEMS[reqId].grade}
                                      </span>
                                    </div>
                                  </div>
                                  <ArrowRight className="w-3.5 h-3.5 text-slate-600 group-hover:text-emerald-400 transition-colors flex-shrink-0" />
                                </button>
                              ))}
                            </div>
                          </div>
                        );
                      })}
                    </div>
                  )}

                  {/* Advanced Formulas That Use This Item */}
                  {Object.entries(RECIPES).some(([key]) => key.split('|')[1].split(',').includes(inspectedItem)) && (
                    <div>
                      <h4 className="text-[10px] uppercase tracking-[0.22em] text-amber-300 font-bold mb-3 flex items-center gap-2">
                        <Sparkles className="w-3.5 h-3.5"/> Used in Further Preparations
                      </h4>
                      <div className="space-y-2">
                        {Object.entries(RECIPES)
                          .filter(([key]) => key.split('|')[1].split(',').includes(inspectedItem))
                          .map(([key, resId]) => {
                            const [actStr] = key.split('|');
                            const isKnown = discoveredItems.includes(resId);
                            const resItem = ITEMS[resId];
                            return (
                              <button
                                key={key}
                                type="button"
                                onClick={() => isKnown && setInspectedItem(resId)}
                                className={`w-full flex items-center justify-between gap-3 p-3 rounded-xl border text-left transition-colors ${
                                  isKnown
                                    ? 'bg-slate-900/80 border-white/10 hover:border-amber-400/45 cursor-pointer'
                                    : 'bg-slate-950/60 border-white/[0.05] opacity-60 cursor-default'
                                }`}
                              >
                                <div className="flex items-center gap-3">
                                  <div className={`w-8 h-8 rounded-lg flex items-center justify-center border ${isKnown ? `${resItem.bg} border-white/15` : 'bg-slate-950 border-white/5'}`}>
                                    {isKnown ? getIcon(resItem.icon, `w-4 h-4 ${resItem.color}`) : <Lock className="w-3.5 h-3.5 text-slate-600" />}
                                  </div>
                                  <div>
                                    <span className="text-[10px] sm:text-xs font-bold text-slate-100 uppercase tracking-wider block">
                                      {isKnown ? resItem.name : 'Undiscovered Formula'}
                                    </span>
                                    <span className="text-[8.5px] text-slate-400 uppercase tracking-wider block">
                                      Method: {ACTIONS[actStr].name} {isKnown ? `• Grade ${resItem.grade}` : ''}
                                    </span>
                                  </div>
                                </div>
                                {isKnown && <ArrowRight className="w-3.5 h-3.5 text-amber-300 flex-shrink-0" />}
                              </button>
                            );
                          })}
                      </div>
                    </div>
                  )}

                </div>
              </div>
            </>
          )}
        </div>
      </main>
      
      {/* Custom Keyframes & StarClan Atmospheric Effects */}
      <style dangerouslySetInnerHTML={{__html: `
        .custom-scrollbar::-webkit-scrollbar { width: 6px; height: 6px; }
        .custom-scrollbar::-webkit-scrollbar-track { background: transparent; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.14); border-radius: 10px; }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover { background: rgba(52, 211, 153, 0.55); }
        
        .star-mote {
          position: absolute;
          width: 3px;
          height: 3px;
          border-radius: 9999px;
          background: radial-gradient(circle, #ffffff 0%, #6ee7b7 60%, transparent 100%);
          box-shadow: 0 0 10px #6ee7b7, 0 0 20px #34d399;
          animation: floatStar 7s ease-in-out infinite;
          opacity: 0.45;
        }
        .animation-delay-500 { animation-delay: 0.5s; }
        .animation-delay-1000 { animation-delay: 1s; }
        .animation-delay-1500 { animation-delay: 1.5s; }
        .animation-delay-2000 { animation-delay: 2s; }
        .animation-delay-2500 { animation-delay: 2.5s; }

        @keyframes floatStar {
          0%, 100% { transform: translateY(0px) scale(0.8); opacity: 0.25; }
          50% { transform: translateY(-22px) scale(1.3); opacity: 0.8; }
        }

        @keyframes slide {
          0% { transform: translateX(-150%); }
          100% { transform: translateX(400%); }
        }

        @keyframes spinSlow {
          0% { transform: rotate(0deg); }
          100% { transform: rotate(360deg); }
        }

        @keyframes spinReverse {
          0% { transform: rotate(360deg); }
          100% { transform: rotate(0deg); }
        }

        @keyframes spinFast {
          0% { transform: rotate(0deg); }
          100% { transform: rotate(360deg); }
        }

        @keyframes dashFlow {
          to { stroke-dashoffset: -28; }
        }

        @keyframes floatItem {
          0%, 100% { transform: translateY(0px); }
          50% { transform: translateY(-3px); }
        }
        
        @keyframes shake {
          0%, 100% { transform: translateX(0) scale(1); }
          10%, 30%, 50%, 70%, 90% { transform: translateX(-4px) scale(0.98); border-color: rgba(239, 68, 68, 0.5); }
          20%, 40%, 60%, 80% { transform: translateX(4px) scale(0.98); border-color: rgba(239, 68, 68, 0.5); }
        }
        .animate-shake {
          animation: shake 0.5s cubic-bezier(.36,.07,.19,.97) both;
        }
      `}} />
    </div>
  );
}
















































Masticate (Chew / Crush)
Marigold → Marigold Pulp & Juice

Horsetail → Crushed Horsetail Poultice

Comfrey → Comfrey Root Paste

Burdock Root → Burdock Anti-Infection Pulp

Goldenrod → Crushed Goldenrod Poultice

Dock → Soothing Dock Leaf Mash

Chervil → Chervil Root & Leaf Pulp

Yarrow → Crushed Yarrow Emetic Mash

Poppy Seeds → Crushed Poppy Seed Paste

Celandine → Fresh Celandine Sap

Blackberry Leaves → Mashed Blackberry Leaf Pulp

Oak Moss → Shredded Moss Absorbent Pad

Campfire Charcoal → Ground Activated Charcoal Powder

Deathberries → Crushed Yew Seed Pulp

Soak / Dew-Steep
Morning Dew + Catmint → Catmint Greencough Infusion

Morning Dew + Feverfew → Feverfew Cooling Draught

Morning Dew + Borage → Borage Fever & Milk Tonic

Morning Dew + Juniper → Juniper Bellyache Tonic

Morning Dew + Thyme → Thyme Shock-Calming Tea

Morning Dew + Coltsfoot → Coltsfoot Wheezing Infusion

Morning Dew + Tansy → Tansy Cough & Joint Draught

Morning Dew + Lavender → Lavender Fever & Calm Infusion

Morning Dew + Watermint → Watermint Bellyache Draught

Morning Dew + Mallow Leaves → Mallow Soothing Throat Tea

Morning Dew + Fresh Celandine Sap → Dew-Diluted Celandine Eye Wash

Morning Dew + Ground Activated Charcoal Powder → Activated Charcoal Toxin Slurry

Cobwebs + Marigold Pulp & Juice → Marigold-Soaked Cobwebs

Sun-Cure / Simmer
Marigold-Soaked Cobwebs → Sun-Cured Marigold Gauze

Morning Dew + Willow Bark → Simmered Willow Pain Decoction

Morning Dew + Alder Bark → Simmered Alder Toothache Rinse

Morning Dew + Chickweed → Simmered Chickweed Greencough Broth

Morning Dew + Fennel → Fennel Hip-Pain Decoction

Morning Dew + Sorrel → Sorrel Appetite & Strength Broth

Honeycomb + Catmint → Honey-Soothed Catmint Syrup

Honeycomb + Coltsfoot + Tansy → Triple-Herb Cough Syrup

Pine Pitch → Warmed Liquid Pine Resin

Cobwebs + Crushed Horsetail Poultice → Sun-Cured Horsetail Bandage

Morning Dew + Water Hemlock → Concentrated Hemlock Extraction

Render / Extract
Honeycomb + Marigold Pulp & Juice → Marigold & Honey Wound Salve

Honeycomb + Comfrey Root Paste → Comfrey & Honey Joint Ointment

Honeycomb + Soothing Dock Leaf Mash → Dock & Honey Burn Soother

Honeycomb + Ragwort + Juniper → Ragwort & Juniper Joint Rub

Warmed Liquid Pine Resin + Ground Activated Charcoal Powder → Black Pitch Drawing Salve

Mouse Bile + Oak Moss → Tick-Removing Bile Sponge

Honeycomb + Crushed Yew Seed Pulp → Honey-Masked Yew Paste

Honeycomb + Foxglove Seeds → Sweetened Foxglove Heart Poison

Morning Dew + Nightshade + Holly Berries → Belladonna & Holly Berry Tincture

Bind / Assemble
Cobwebs + Marigold Pulp & Juice + Crushed Horsetail Poultice → Dual-Herb Battle Trauma Pack

Shredded Moss Absorbent Pad + Burdock Anti-Infection Pulp + Cobwebs → Deep Rat-Bite Infection Poultice

Shredded Moss Absorbent Pad + Chervil Root & Leaf Pulp + Cobwebs → Infected Wound Drawing Wrap

Straight Hazel Twigs + Comfrey Root Paste + Cobwebs → Hazel-Comfrey Rigid Bone Splint

Shredded Moss Absorbent Pad + Warmed Liquid Pine Resin + Sun-Cured Marigold Gauze → Waterproof Resin Trauma Seal

Crushed Poppy Seed Paste + Lavender + Honeycomb → Deep Sleep & Trauma Sedative Ball

Crushed Yew Seed Pulp + Concentrated Hemlock Extraction + Foxglove Seeds + Nightshade → StarClan's Bane






































































































import React, { useState, useEffect, useRef, useMemo } from 'react';
import {
    Sparkles, Plus, Loader2, Send, MonitorPlay, Maximize2, Minimize2,
    Volume2, VolumeX, Menu, X, MapPin, AlertCircle, Upload,
    ArrowDownToLine, ChevronRight, Activity, Scan, ShieldAlert,
    Eye, EyeOff, RadioTower, BrainCircuit, HeartPulse, Fingerprint,
    Skull, Flame, RefreshCw, Layers, Cpu, Network,
    Play, Trash2, Crosshair, MessageSquare, BookOpen, ShieldCheck,
    Download, ArrowDown, ArrowUp, Palette, Thermometer, Compass
} from 'lucide-react';

// ============================================================================
// 1. AUDIO & BINARY UTILITIES
// ============================================================================

function base64ToArrayBuffer(base64) {
    const binaryString = window.atob(base64);
    const bytes = new Uint8Array(binaryString.length);
    for (let i = 0; i < binaryString.length; i++) {
        bytes[i] = binaryString.charCodeAt(i);
    }
    return bytes.buffer;
}

function pcmToWav(pcm16, sampleRate = 24000) {
    const buffer = new ArrayBuffer(44 + pcm16.length * 2);
    const view = new DataView(buffer);
    const writeString = (v, o, s) => {
        for (let i = 0; i < s.length; i++) v.setUint8(o + i, s.charCodeAt(i));
    };
    writeString(view, 0, 'RIFF');
    view.setUint32(4, 36 + pcm16.length * 2, true);
    writeString(view, 8, 'WAVE');
    writeString(view, 12, 'fmt ');
    view.setUint32(16, 16, true);
    view.setUint16(20, 1, true);
    view.setUint16(22, 1, true);
    view.setUint32(24, sampleRate, true);
    view.setUint32(28, sampleRate * 2, true);
    view.setUint16(32, 2, true);
    view.setUint16(34, 16, true);
    writeString(view, 36, 'data');
    view.setUint32(40, pcm16.length * 2, true);
    for (let i = 0; i < pcm16.length; i++) {
        view.setInt16(44 + i * 2, pcm16[i], true);
    }
    return new Blob([buffer], { type: 'audio/wav' });
}

// ============================================================================
// 2. RESILIENT API, JSON EXTRACTION & COMPARATIVE ANATOMY NORMALIZATION
// ============================================================================

async function fetchWithBackoff(url, options, maxRetries = 3) {
    let delay = 850;
    for (let attempt = 0; attempt <= maxRetries; attempt++) {
        try {
            const response = await fetch(url, options);
            if (response.ok) return response;
            if ((response.status === 429 || response.status >= 500) && attempt < maxRetries) {
                await new Promise((r) => setTimeout(r, delay));
                delay *= 2;
                continue;
            }
            const errBody = await response.text();
            throw new Error(`HTTP ${response.status}: ${errBody.slice(0, 200)}`);
        } catch (err) {
            if (attempt === maxRetries) throw err;
            await new Promise((r) => setTimeout(r, delay));
            delay *= 2;
        }
    }
}

const ROLEPLAY_SAFETY_SETTINGS = [
    { category: 'HARM_CATEGORY_HARASSMENT', threshold: 'BLOCK_ONLY_HIGH' },
    { category: 'HARM_CATEGORY_HATE_SPEECH', threshold: 'BLOCK_ONLY_HIGH' },
    { category: 'HARM_CATEGORY_SEXUALLY_EXPLICIT', threshold: 'BLOCK_ONLY_HIGH' },
    { category: 'HARM_CATEGORY_DANGEROUS_CONTENT', threshold: 'BLOCK_ONLY_HIGH' }
];

function extractCandidateText(apiResponse) {
    const candidate = apiResponse?.candidates?.[0];
    if (!candidate) {
        const blockReason = apiResponse?.promptFeedback?.blockReason;
        throw new Error(
            blockReason
                ? `Prompt filtered (${blockReason}). Try rephrasing gently.`
                : 'No response returned from neural model.'
        );
    }
    const parts = candidate?.content?.parts || [];
    const text = parts
        .map((p) => (typeof p.text === 'string' ? p.text : ''))
        .join('')
        .trim();

    if (!text) {
        throw new Error(
            `Empty model output (finishReason: ${candidate.finishReason || 'UNKNOWN'}).`
        );
    }
    return text;
}

function extractJSON(text) {
    if (!text) return null;
    try {
        let clean = text.trim();
        if (clean.startsWith('```json')) {
            clean = clean.replace(/^```json\s*/i, '').replace(/\s*```$/, '');
        } else if (clean.startsWith('```')) {
            clean = clean.replace(/^```\s*/, '').replace(/\s*```$/, '');
        }

        const match = clean.match(/\{[\s\S]*\}/);
        const candidateStr = match ? match[0] : clean;

        try {
            return JSON.parse(candidateStr);
        } catch (_) {
            // Repair trailing commas or unescaped control characters inside strings
            const repaired = candidateStr
                .replace(/,\s*([}\]])/g, '$1')
                .replace(/[\u0000-\u0019]+/g, ' ');
            return JSON.parse(repaired);
        }
    } catch (e) {
        console.error('JSON Parse Error:', text);
        throw new Error('Neural matrix decoding error. Re-synchronizing.');
    }
}

/**
 * Translates graphic anatomical words into safe-for-work, biologically vivid,
 * genre-faithful visual descriptions that honor the character's exact art style.
 */
function sanitizeVisualPrompt(rawText, isSciFi = false) {
    if (!rawText) {
        return isSciFi
            ? 'sleek illuminated interior compartment with atmospheric depth'
            : 'warm natural biological interior cavity with soft organic mucosal walls and atmospheric light';
    }
    return rawText
        .replace(
            /\b(swallow|swallowed|swallowing|eat|eaten|eating|vore|digest|digestion|digestive|acid|acids|stomach acid|flesh|fleshy|guts|viscera|visceral|gore|blood|bloody|saliva|drool|slime|slimy|mucus|intestine|intestines|bowel|colon|villi)\b/gi,
            (match) => {
                const lower = match.toLowerCase();
                if (lower.includes('acid')) {
                    return isSciFi
                        ? 'glowing golden plasma energy pool'
                        : 'shallow shimmering amber-gold liquid pool with gentle warm vapor';
                }
                if (lower.includes('blood')) {
                    return isSciFi
                        ? 'crimson energy conduits'
                        : 'delicate crimson vascular veins beneath warm translucent tissue';
                }
                if (lower.includes('flesh') || lower.includes('guts') || lower.includes('viscera')) {
                    return isSciFi
                        ? 'sculpted biomechanical interior walls'
                        : 'soft, warm, natural rose-crimson organic walls with rhythmic muscular folds';
                }
                if (
                    lower.includes('saliva') ||
                    lower.includes('slime') ||
                    lower.includes('mucus') ||
                    lower.includes('drool')
                ) {
                    return 'glistening dewy moisture and natural wet sheen';
                }
                if (lower.includes('digest')) {
                    return 'warm radiant body heat and soft rising mist';
                }
                if (lower.includes('villi')) {
                    return 'velvety carpet of soft undulating organic fronds';
                }
                if (lower.includes('intestine') || lower.includes('bowel') || lower.includes('colon')) {
                    return 'winding warm velvety organic corridor lined with soft undulating folds';
                }
                return 'vast natural interior chamber';
            }
        )
        .replace(/\s+/g, ' ')
        .trim();
}

/**
 * Provides biologically authentic fallback anatomy templates tailored to species category
 * (Never forcing an unrealistic Stomach -> Heart jump!)
 */
function getSpeciesDefaultAnatomy(speciesCategory = 'human_giant') {
    switch (speciesCategory) {
        case 'dragon_reptile':
            return [
                {
                    id: 'outside',
                    name: 'Outside',
                    organType: 'Exterior',
                    temperature: 'Ambient',
                    isOutside: true,
                    depthPercentage: 0,
                    connectedTo: ['maw'],
                    internalPrompt: '',
                    externalPrompt: 'Open exterior environment right beside the dragon'
                },
                {
                    id: 'maw',
                    name: 'Maw',
                    organType: 'Oral Cavity',
                    temperature: '39°C Warm',
                    isOutside: false,
                    depthPercentage: 20,
                    connectedTo: ['outside', 'gullet'],
                    internalPrompt:
                        'Vast warm cavern of the dragon maw framed by ivory fangs, grooved muscular tongue, ridged palate, and faint curls of warm breath smoke',
                    externalPrompt: 'Close exterior view of the dragon'
                },
                {
                    id: 'gullet',
                    name: 'Gullet',
                    organType: 'Esophagus',
                    temperature: '41°C Humid',
                    isOutside: false,
                    depthPercentage: 42,
                    connectedTo: ['maw', 'crop'],
                    internalPrompt:
                        'Long, ribbed, warm muscular throat passage with glistening longitudinal folds and gentle ambient ember glow from below',
                    externalPrompt: 'Exterior view of the dragon'
                },
                {
                    id: 'crop',
                    name: 'Crop',
                    organType: 'Storage Pouch',
                    temperature: '42°C Radiant',
                    isOutside: false,
                    depthPercentage: 65,
                    connectedTo: ['gullet', 'stomach'],
                    internalPrompt:
                        'Broad, elastic upper chamber with thick pleated walls and warm golden-orange bioluminescent veins',
                    externalPrompt: 'Exterior view of the dragon'
                },
                {
                    id: 'stomach',
                    name: 'Stomach',
                    organType: 'Gastric Vault',
                    temperature: '44°C Volcanic',
                    isOutside: false,
                    depthPercentage: 85,
                    connectedTo: ['crop', 'intestines'],
                    internalPrompt:
                        'Immense vaulted gastric chamber with deep rugae ridges, warm amber liquid pool reflecting fiery bio-luminescence, and rising mist',
                    externalPrompt: 'Exterior view of the dragon'
                },
                {
                    id: 'intestines',
                    name: 'Intestines',
                    organType: 'Lower Tract',
                    temperature: '43°C Dense',
                    isOutside: false,
                    depthPercentage: 98,
                    connectedTo: ['stomach'],
                    internalPrompt:
                        'Winding, velvety warm organic tunnel lined with soft undulating folds and gentle rhythmic waves',
                    externalPrompt: 'Exterior view of the dragon'
                }
            ];

        case 'robot_mech':
            return [
                {
                    id: 'outside',
                    name: 'Outside',
                    organType: 'Exterior',
                    temperature: 'Ambient',
                    isOutside: true,
                    depthPercentage: 0,
                    connectedTo: ['intake'],
                    internalPrompt: '',
                    externalPrompt: 'Exterior environment beside the mechanical entity'
                },
                {
                    id: 'intake',
                    name: 'Intake Hatch',
                    organType: 'Entry Airlock',
                    temperature: '24°C Pressurized',
                    isOutside: false,
                    depthPercentage: 22,
                    connectedTo: ['outside', 'conduit'],
                    internalPrompt:
                        'Armored mechanical entry bay with heavy hydraulic iris doors, brushed alloy ribs, and warm diagnostic light strips',
                    externalPrompt: 'Exterior view of the machine'
                },
                {
                    id: 'conduit',
                    name: 'Transfer Chute',
                    organType: 'Transport Shaft',
                    temperature: '28°C Hum',
                    isOutside: false,
                    depthPercentage: 48,
                    connectedTo: ['intake', 'containment'],
                    internalPrompt:
                        'Smooth cylindrical alloy transfer tunnel lined with recessed guide rails and soft amber maintenance beacons',
                    externalPrompt: 'Exterior view of the machine'
                },
                {
                    id: 'containment',
                    name: 'Containment Bay',
                    organType: 'Central Hold',
                    temperature: '31°C Warm',
                    isOutside: false,
                    depthPercentage: 75,
                    connectedTo: ['conduit', 'core'],
                    internalPrompt:
                        'Spacious central holding chamber with cushioned polymer walls, coolant mist vents, and rhythmic mechanical hum',
                    externalPrompt: 'Exterior view of the machine'
                },
                {
                    id: 'core',
                    name: 'Reactor Core',
                    organType: 'Power Heart',
                    temperature: '38°C Radiant',
                    isOutside: false,
                    depthPercentage: 95,
                    connectedTo: ['containment'],
                    internalPrompt:
                        'Deepest inner sanctum housing a suspended, warmly pulsing fusion sphere surrounded by magnetic rings',
                    externalPrompt: 'Exterior view of the machine'
                }
            ];

        case 'marine_leviathan':
            return [
                {
                    id: 'outside',
                    name: 'Outside',
                    organType: 'Exterior',
                    temperature: 'Ambient',
                    isOutside: true,
                    depthPercentage: 0,
                    connectedTo: ['maw'],
                    internalPrompt: '',
                    externalPrompt: 'Open expanse beside the colossal leviathan'
                },
                {
                    id: 'maw',
                    name: 'Maw',
                    organType: 'Baleen Cavern',
                    temperature: '36°C Misty',
                    isOutside: false,
                    depthPercentage: 20,
                    connectedTo: ['outside', 'throat'],
                    internalPrompt:
                        'Cathedral-sized oral cavern framed by sweeping ivory baleen plates, vast soft tongue floor, and diffused light filtering in',
                    externalPrompt: 'Exterior view of the leviathan'
                },
                {
                    id: 'throat',
                    name: 'Throat',
                    organType: 'Esophageal Passage',
                    temperature: '37°C Humid',
                    isOutside: false,
                    depthPercentage: 42,
                    connectedTo: ['maw', 'forestomach'],
                    internalPrompt:
                        'Wide, deeply pleated muscular passage gently undulating with bioluminescent cyan-violet speckles along the walls',
                    externalPrompt: 'Exterior view of the leviathan'
                },
                {
                    id: 'forestomach',
                    name: 'Forestomach',
                    organType: 'First Chamber',
                    temperature: '38°C Warm',
                    isOutside: false,
                    depthPercentage: 65,
                    connectedTo: ['throat', 'stomach'],
                    internalPrompt:
                        'Vast domed organic vault with smooth, glistening rose-violet walls and soft ethereal bioluminescence',
                    externalPrompt: 'Exterior view of the leviathan'
                },
                {
                    id: 'stomach',
                    name: 'Main Stomach',
                    organType: 'Primary Gastric Vault',
                    temperature: '39°C Deep',
                    isOutside: false,
                    depthPercentage: 84,
                    connectedTo: ['forestomach', 'intestines'],
                    internalPrompt:
                        'Enormous softly glowing gastric chamber with undulating mucosal folds, shallow golden liquid pool, and warm mist',
                    externalPrompt: 'Exterior view of the leviathan'
                },
                {
                    id: 'intestines',
                    name: 'Intestines',
                    organType: 'Labyrinth Tract',
                    temperature: '38.5°C Cozy',
                    isOutside: false,
                    depthPercentage: 98,
                    connectedTo: ['stomach'],
                    internalPrompt:
                        'Winding velvety organic corridor with soft rhythmic walls and gentle bioluminescent shimmer',
                    externalPrompt: 'Exterior view of the leviathan'
                }
            ];

        case 'human_giant':
        case 'mammal_beast':
        case 'fantasy_creature':
        default:
            return [
                {
                    id: 'outside',
                    name: 'Outside',
                    organType: 'Exterior',
                    temperature: 'Ambient',
                    isOutside: true,
                    depthPercentage: 0,
                    connectedTo: ['mouth'],
                    internalPrompt: '',
                    externalPrompt: 'Open exterior environment right beside the character'
                },
                {
                    id: 'mouth',
                    name: 'Mouth',
                    organType: 'Oral Cavity',
                    temperature: '36.8°C Humid',
                    isOutside: false,
                    depthPercentage: 20,
                    connectedTo: ['outside', 'throat'],
                    internalPrompt:
                        'Warm, naturally lit oral cavern framed by teeth, soft velvety tongue floor, arched palate, and warm breath',
                    externalPrompt: 'Close exterior view of the character'
                },
                {
                    id: 'throat',
                    name: 'Throat',
                    organType: 'Esophagus',
                    temperature: '37.2°C Warm',
                    isOutside: false,
                    depthPercentage: 44,
                    connectedTo: ['mouth', 'stomach'],
                    internalPrompt:
                        'Soft, narrow, ribbed muscular passage with glistening rose-pink longitudinal folds leading gently downward',
                    externalPrompt: 'Exterior view of the character'
                },
                {
                    id: 'stomach',
                    name: 'Stomach',
                    organType: 'Gastric Chamber',
                    temperature: '37.8°C Cozy',
                    isOutside: false,
                    depthPercentage: 72,
                    connectedTo: ['throat', 'intestines'],
                    internalPrompt:
                        'Spacious, warm, softly illuminated organic chamber with natural crimson-rose rugae folds, gentle mist, and shallow shimmering amber liquid',
                    externalPrompt: 'Exterior view of the character'
                },
                {
                    id: 'intestines',
                    name: 'Intestines',
                    organType: 'Intestinal Tract',
                    temperature: '37.6°C Deep',
                    isOutside: false,
                    depthPercentage: 95,
                    connectedTo: ['stomach'],
                    internalPrompt:
                        'Winding, cushioned, velvety warm organic tunnel lined with soft undulating mucosal folds and gentle rhythmic motion',
                    externalPrompt: 'Exterior view of the character'
                }
            ];
    }
}

/**
 * Normalizes the anatomy graph so every node has valid bidirectional connections,
 * biological metadata, and graceful anatomical coordinates on the body schematic.
 */
function normalizeAnatomyGraph(rawGraph, speciesCategory = 'human_giant') {
    const graph = Array.isArray(rawGraph) ? rawGraph.map((n) => ({ ...n })) : [];

    if (graph.length < 3) {
        const fallback = getSpeciesDefaultAnatomy(speciesCategory);
        return normalizeAnatomyGraph(fallback, speciesCategory);
    }

    let outsideNode = graph.find((n) => n.id === 'outside' || n.isOutside);
    if (!outsideNode) {
        const firstInternal = graph[0]?.id || 'mouth';
        outsideNode = {
            id: 'outside',
            name: 'Outside',
            organType: 'Exterior',
            temperature: 'Ambient',
            isOutside: true,
            depthPercentage: 0,
            connectedTo: [firstInternal],
            internalPrompt: '',
            externalPrompt: 'Open exterior environment surrounding the character'
        };
        graph.unshift(outsideNode);
    } else {
        outsideNode.id = 'outside';
        outsideNode.name = 'Outside';
        outsideNode.isOutside = true;
        outsideNode.depthPercentage = 0;
        outsideNode.organType = outsideNode.organType || 'Exterior';
        outsideNode.temperature = outsideNode.temperature || 'Ambient';
    }

    if ((!outsideNode.connectedTo || outsideNode.connectedTo.length === 0) && graph.length > 1) {
        outsideNode.connectedTo = [graph[1].id];
    }

    const nodeMap = new Map(graph.map((n) => [n.id, n]));
    graph.forEach((node) => {
        if (!Array.isArray(node.connectedTo)) node.connectedTo = [];
        node.connectedTo = node.connectedTo.filter((id) => nodeMap.has(id) && id !== node.id);
        node.organType = node.organType || (node.isOutside ? 'Exterior' : 'Chamber');
        node.temperature = node.temperature || (node.isOutside ? 'Ambient' : '37.5°C Warm');

        node.connectedTo.forEach((targetId) => {
            const target = nodeMap.get(targetId);
            if (target) {
                if (!Array.isArray(target.connectedTo)) target.connectedTo = [];
                if (!target.connectedTo.includes(node.id)) {
                    target.connectedTo.push(node.id);
                }
            }
        });
    });

    const sorted = [...graph].sort((a, b) => (a.depthPercentage || 0) - (b.depthPercentage || 0));
    for (let i = 0; i < sorted.length - 1; i++) {
        const curr = nodeMap.get(sorted[i].id);
        const next = nodeMap.get(sorted[i + 1].id);
        if (!curr.connectedTo.includes(next.id)) curr.connectedTo.push(next.id);
        if (!next.connectedTo.includes(curr.id)) next.connectedTo.push(curr.id);
    }

    // Position nodes along a graceful anatomical S-curve inside the body contour
    const anatomicalCoords = [
        { x: 14, y: 26 }, // Outside (near head/mouth)
        { x: 34, y: 28 }, // Mouth / Maw
        { x: 47, y: 45 }, // Throat / Gullet
        { x: 62, y: 58 }, // Stomach / Crop
        { x: 76, y: 74 }, // Intestines / Lower Tract
        { x: 87, y: 60 }  // Optional 6th deep chamber
    ];

    sorted.forEach((node, idx) => {
        const target = nodeMap.get(node.id);
        if (idx < anatomicalCoords.length) {
            target.x = anatomicalCoords[idx].x;
            target.y = anatomicalCoords[idx].y;
        } else {
            const progress = sorted.length > 1 ? idx / (sorted.length - 1) : 0;
            target.x = Math.round(14 + progress * 74);
            target.y = idx % 2 === 0 ? 44 : 68;
        }
    });

    return Array.from(nodeMap.values());
}

/**
 * Parses roleplay text so **double-asterisk actions** (and legacy *single-asterisk* actions)
 * render as expressive, flowing inline stage directions distinct from spoken dialogue.
 */
const renderFormattedText = (text, isUser = false) => {
    if (!text) return null;
    const parts = text.split(/(\*\*[^*]+\*\*|\*[^*]+\*)/g);
    return parts.map((part, i) => {
        const isDouble = part.startsWith('**') && part.endsWith('**') && part.length > 4;
        const isSingle = !isDouble && part.startsWith('*') && part.endsWith('*') && part.length > 2;
        if (isDouble || isSingle) {
            const cleanAction = isDouble ? part.slice(2, -2).trim() : part.slice(1, -1).trim();
            return (
                <span
                    key={i}
                    className={`italic font-medium mx-1 px-2 py-0.5 rounded-lg text-[0.92em] inline-block align-baseline transition-colors ${
                        isUser
                            ? 'text-cyan-200/95 bg-cyan-950/75 border border-cyan-400/30'
                            : 'text-violet-200/95 bg-violet-950/75 border border-violet-400/30'
                    }`}
                >
                    *{cleanAction}*
                </span>
            );
        }
        return <span key={i}>{part}</span>;
    });
};

/**
 * Separates player input into **physical actions** and spoken dialogue
 * so the AI agents accurately distinguish what the player did vs. what they said.
 */
function parseRoleplayInput(rawInput) {
    if (!rawInput) return { actions: [], speech: '' };
    const actions = [];
    const speech = rawInput
        .replace(/\*\*([^*]+)\*\*/g, (_, act) => {
            if (act.trim()) actions.push(act.trim());
            return ' ';
        })
        .replace(/\*([^*]+)\*/g, (_, act) => {
            if (act.trim()) actions.push(act.trim());
            return ' ';
        })
        .replace(/\s+/g, ' ')
        .trim();
    return { actions, speech };
}

// ============================================================================
// 3. CURATED ART STYLES & GENRE-AUTHENTIC PRESET ARCHETYPES
// ============================================================================

const VISUAL_STYLE_PRESETS = [
    {
        label: 'Live-Action Film',
        prompt: 'Photorealistic 35mm cinema film still, natural volumetric sunlight, tactile skin/fur/scale textures, shallow depth of field, IMAX framing'
    },
    {
        label: 'Anime / Ghibli',
        prompt: 'Lush hand-painted anime feature film art style, expressive cel-shaded character linework, painterly gouache backgrounds, warm atmospheric light'
    },
    {
        label: '3D Animated Feature',
        prompt: 'High-end stylized 3D animated feature film render, expressive facial animation, subsurface scattering, rich Pixar/DreamWorks lighting'
    },
    {
        label: 'Dark Fantasy Oil',
        prompt: 'Masterwork classical oil painting, dramatic chiaroscuro candlelight, rich impasto brushwork, detailed fantasy realism'
    },
    {
        label: 'Wildlife Documentary',
        prompt: 'National Geographic telephoto wildlife photography, crisp natural daylight, authentic fur and environment detail, raw unedited realism'
    }
];

const PRESET_ARCHETYPES = [
    {
        name: 'Ignis, Elder Red Dragon',
        tag: 'DRAGON',
        style: VISUAL_STYLE_PRESETS[3].prompt,
        prompt: 'An ancient, proud, intelligent red dragon resting inside a sun-drenched mountain cavern filled with gold and warm volcanic steam. Realistic reptilian scales, expressive amber eyes, grounded fantasy realism—zero sci-fi elements.'
    },
    {
        name: 'Lyra, Giant Forest Elf',
        tag: 'GIANTESS',
        style: VISUAL_STYLE_PRESETS[0].prompt,
        prompt: 'A towering 60-foot gentle forest giantess wearing woven linen and leather tunic in an ancient sunlit redwood forest. Grounded, warm, realistic human personality, expressive face, natural daylight photography.'
    },
    {
        name: 'Fenrir, Colossal Timber Wolf',
        tag: 'BEAST',
        style: VISUAL_STYLE_PRESETS[4].prompt,
        prompt: 'A gigantic, majestic grey timber wolf lying in a misty alpine pine valley at golden hour. Realistic thick fur, intelligent golden eyes, natural wildlife behavior and warm breath.'
    },
    {
        name: 'Bowser, Koopa King',
        tag: 'CANON',
        style: VISUAL_STYLE_PRESETS[2].prompt,
        prompt: 'Bowser, the bombastic, proud, surprisingly charismatic King of the Koopas in his grand stone throne hall. Authentic canon personality—gruff, boastful, comedic yet formidable.'
    },
    {
        name: 'Aurelia, Star-Whale',
        tag: 'LEVIATHAN',
        style: VISUAL_STYLE_PRESETS[1].prompt,
        prompt: 'A colossal, serene celestial leviathan whale drifting gracefully through soft pastel nebula clouds, gentle ancient voice, luminous organic interior.'
    }
];

// ============================================================================
// 4. SPECIALIZED UI SUB-COMPONENTS
// ============================================================================

/**
 * Interactive Anatomical Body-Map Schematic SVG
 * Dynamically renders an anatomical silhouette contour tailored to the character's species,
 * displays organ type & temperature, and triggers natural character-driven scene events on click.
 */
function AnatomySchematicSVG({
    graph,
    currentLocationId,
    charName,
    speciesCategory = 'human_giant',
    onNavigate,
    disabled
}) {
    const [hoveredNodeId, setHoveredNodeId] = useState(null);

    if (!graph || graph.length === 0) return null;

    const currentNode = graph.find((n) => n.id === currentLocationId) || graph[0];
    const reachableIds = new Set(currentNode?.connectedTo || []);

    const edges = [];
    const seenEdges = new Set();
    graph.forEach((node) => {
        (node.connectedTo || []).forEach((targetId) => {
            const target = graph.find((n) => n.id === targetId);
            if (!target) return;
            const key = [node.id, target.id].sort().join('--');
            if (!seenEdges.has(key)) {
                seenEdges.add(key);
                edges.push({ from: node, to: target, key });
            }
        });
    });

    // Species-adaptive anatomical silhouette contour path
    const getSilhouettePath = () => {
        switch (speciesCategory) {
            case 'dragon_reptile':
                return 'M 24 22 C 30 14, 42 15, 46 24 C 50 32, 54 38, 66 42 C 80 46, 92 58, 94 74 C 86 84, 68 86, 56 76 C 46 66, 40 50, 32 38 C 25 32, 22 27, 24 22 Z';
            case 'marine_leviathan':
                return 'M 22 28 C 34 14, 64 16, 86 38 C 95 48, 96 66, 84 78 C 68 88, 42 82, 28 62 C 20 50, 18 36, 22 28 Z';
            case 'robot_mech':
                return 'M 28 16 L 52 16 L 58 30 L 82 36 L 88 78 L 62 86 L 44 74 L 36 42 L 26 32 Z';
            default:
                // Humanoid / Mammalian Torso & Head Cross-Section Silhouette
                return 'M 27 20 C 33 12, 46 13, 50 22 C 53 30, 56 35, 68 40 C 82 46, 88 64, 84 82 C 76 90, 58 88, 50 76 C 44 65, 42 48, 34 38 C 27 33, 24 26, 27 20 Z';
        }
    };

    const hoveredNode = graph.find((x) => x.id === hoveredNodeId);

    return (
        <div className="relative w-full h-72 bg-[#030309]/95 rounded-2xl border border-white/15 overflow-hidden select-none shadow-inner">
            <svg className="w-full h-full" viewBox="0 0 100 100" preserveAspectRatio="none">
                <defs>
                    <pattern id="bioGrid" width="8" height="8" patternUnits="userSpaceOnUse">
                        <path
                            d="M 8 0 L 0 0 0 8"
                            fill="none"
                            stroke="rgba(255,255,255,0.035)"
                            strokeWidth="0.25"
                        />
                    </pattern>
                    <linearGradient id="bodyContourGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                        <stop offset="0%" stopColor="rgba(139, 92, 246, 0.14)" />
                        <stop offset="50%" stopColor="rgba(244, 63, 94, 0.12)" />
                        <stop offset="100%" stopColor="rgba(245, 158, 11, 0.10)" />
                    </linearGradient>
                    <filter id="neonGlow" x="-50%" y="-50%" width="200%" height="200%">
                        <feGaussianBlur stdDeviation="1.3" result="coloredBlur" />
                        <feMerge>
                            <feMergeNode in="coloredBlur" />
                            <feMergeNode in="SourceGraphic" />
                        </feMerge>
                    </filter>
                </defs>

                <rect width="100" height="100" fill="url(#bioGrid)" />

                {/* Translucent Anatomical Body Contour */}
                <path
                    d={getSilhouettePath()}
                    fill="url(#bodyContourGrad)"
                    stroke="rgba(255, 255, 255, 0.12)"
                    strokeWidth="0.5"
                    strokeDasharray="1.5 1"
                />

                {/* Anatomical Tract Conduits */}
                {edges.map(({ from, to, key }) => {
                    const isActivePath =
                        (from.id === currentLocationId && reachableIds.has(to.id)) ||
                        (to.id === currentLocationId && reachableIds.has(from.id));
                    const midX = (from.x + to.x) / 2;
                    const pathD = `M ${from.x} ${from.y} C ${midX} ${from.y}, ${midX} ${to.y}, ${to.x} ${to.y}`;

                    return (
                        <g key={key}>
                            {/* Outer Vessel Sheath */}
                            <path
                                d={pathD}
                                fill="none"
                                stroke={
                                    isActivePath
                                        ? 'rgba(244, 63, 94, 0.25)'
                                        : 'rgba(255, 255, 255, 0.06)'
                                }
                                strokeWidth={isActivePath ? '2.6' : '1.4'}
                                strokeLinecap="round"
                            />
                            {/* Inner Pathway Line */}
                            <path
                                d={pathD}
                                fill="none"
                                stroke={
                                    isActivePath
                                        ? 'rgba(196, 181, 253, 0.9)'
                                        : 'rgba(255, 255, 255, 0.18)'
                                }
                                strokeWidth={isActivePath ? '0.95' : '0.45'}
                                strokeDasharray={isActivePath ? 'none' : '1.4 1.4'}
                            />
                            {isActivePath && (
                                <circle r="0.95" fill="#fda4af" filter="url(#neonGlow)">
                                    <animateMotion dur="2s" repeatCount="indefinite" path={pathD} />
                                </circle>
                            )}
                        </g>
                    );
                })}

                {/* Organ Nodes */}
                {graph.map((node) => {
                    const isCurrent = node.id === currentLocationId;
                    const isReachable = reachableIds.has(node.id);
                    const isHovered = hoveredNodeId === node.id;

                    let nodeColor = '#64748b';
                    if (node.isOutside) nodeColor = '#22d3ee';
                    else if ((node.depthPercentage || 0) >= 85) nodeColor = '#f59e0b';
                    else if ((node.depthPercentage || 0) >= 60) nodeColor = '#f43f5e';
                    else nodeColor = '#a855f7';

                    return (
                        <g
                            key={node.id}
                            onClick={() => {
                                if (!disabled && !isCurrent) {
                                    onNavigate(node);
                                }
                            }}
                            onMouseEnter={() => setHoveredNodeId(node.id)}
                            onMouseLeave={() => setHoveredNodeId(null)}
                            className={!disabled && !isCurrent ? 'cursor-pointer' : 'cursor-default'}
                        >
                            {isCurrent && (
                                <circle
                                    cx={node.x}
                                    cy={node.y}
                                    r="5.5"
                                    fill="none"
                                    stroke={nodeColor}
                                    strokeWidth="0.45"
                                    opacity="0.8"
                                >
                                    <animate
                                        attributeName="r"
                                        from="2.5"
                                        to="8.2"
                                        dur="2s"
                                        repeatCount="indefinite"
                                    />
                                    <animate
                                        attributeName="opacity"
                                        from="0.95"
                                        to="0"
                                        dur="2s"
                                        repeatCount="indefinite"
                                    />
                                </circle>
                            )}

                            {!isCurrent && (
                                <circle
                                    cx={node.x}
                                    cy={node.y}
                                    r={isHovered ? '4.8' : isReachable ? '3.8' : '2.9'}
                                    fill={
                                        isReachable
                                            ? 'rgba(139, 92, 246, 0.24)'
                                            : 'rgba(255,255,255,0.03)'
                                    }
                                    stroke={isReachable ? '#c4b5fd' : 'rgba(255,255,255,0.2)'}
                                    strokeWidth="0.45"
                                />
                            )}

                            <circle
                                cx={node.x}
                                cy={node.y}
                                r={isCurrent ? '2.8' : isReachable ? '2.2' : '1.7'}
                                fill={nodeColor}
                                filter={isCurrent || isReachable ? 'url(#neonGlow)' : undefined}
                            />

                            <text
                                x={node.x}
                                y={node.y + (node.y > 72 ? -4.5 : 5.8)}
                                textAnchor="middle"
                                fill={isCurrent ? '#ffffff' : isReachable ? '#f1f5f9' : '#94a3b8'}
                                fontSize="3.0"
                                fontWeight={isCurrent || isReachable ? '800' : '600'}
                                className="uppercase tracking-wider pointer-events-none"
                            >
                                {node.name}
                            </text>
                        </g>
                    );
                })}
            </svg>

            {/* Top Telemetry Readout Bar */}
            <div className="absolute top-2.5 left-3 right-3 flex items-center justify-between pointer-events-none text-[9px] font-mono uppercase tracking-widest text-zinc-300">
                <span className="flex items-center gap-1.5 bg-black/85 px-2.5 py-1 rounded-lg border border-white/10 truncate">
                    <Crosshair size={10} className="text-violet-400 flex-shrink-0" />
                    {hoveredNode ? (
                        <span className="truncate">
                            {hoveredNode.name} ({hoveredNode.organType}) • {hoveredNode.temperature} •
                            Trigger {charName} Event
                        </span>
                    ) : (
                        <span>
                            {speciesCategory.replace('_', ' ')} Anatomy • Click Organ to Trigger Event
                        </span>
                    )}
                </span>
            </div>
        </div>
    );
}

/**
 * Multi-Agent Pipeline Progress HUD
 */
function PipelineMonitor({ stage, mode = 'turn' }) {
    const stages =
        mode === 'genesis'
            ? [
                  { id: 1, label: 'Persona & Voice', sub: 'Psychology & Cadence' },
                  { id: 2, label: 'Species Anatomy', sub: 'Biological Tract Map' },
                  { id: 3, label: '3-AI Image Studio', sub: 'Style + Critic Verified' }
              ]
            : [
                  { id: 1, label: 'Biomech & Events', sub: 'Slips, Swallow, Resist' },
                  { id: 2, label: 'Method-Actor AI', sub: 'Authentic Voice & Subtext' },
                  { id: 3, label: '3-AI Image Studio', sub: 'Style Lock + Vision Critic' },
                  { id: 4, label: 'Expressive TTS', sub: 'Emotional Voice Synth' }
              ];

    return (
        <div className="bg-[#06060e]/95 backdrop-blur-3xl border border-violet-500/45 rounded-2xl p-3.5 shadow-[0_0_45px_rgba(139,92,246,0.35)] flex flex-col gap-2.5 min-w-[310px]">
            <div className="flex items-center justify-between text-[10px] font-mono uppercase tracking-widest text-violet-300">
                <span className="flex items-center gap-1.5 font-bold">
                    <Cpu size={13} className="animate-spin text-violet-400" /> Segmented AI Pipeline
                </span>
                <span className="text-zinc-400">
                    Stage {Math.min(stage, stages.length)}/{stages.length}
                </span>
            </div>
            <div className="grid grid-cols-2 gap-1.5">
                {stages.map((s) => {
                    const isDone = stage > s.id;
                    const isActive = stage === s.id;
                    return (
                        <div
                            key={s.id}
                            className={`px-2.5 py-1.5 rounded-xl border text-[10px] transition-all flex items-center gap-2 ${
                                isActive
                                    ? 'bg-violet-500/25 border-violet-400/75 text-white shadow-[0_0_15px_rgba(139,92,246,0.35)]'
                                    : isDone
                                    ? 'bg-emerald-500/15 border-emerald-500/40 text-emerald-200'
                                    : 'bg-white/[0.03] border-white/5 text-zinc-500'
                            }`}
                        >
                            {isActive ? (
                                <Loader2
                                    size={12}
                                    className="animate-spin text-violet-300 flex-shrink-0"
                                />
                            ) : isDone ? (
                                <ShieldCheck
                                    size={12}
                                    className="text-emerald-400 flex-shrink-0"
                                />
                            ) : (
                                <div className="w-2 h-2 rounded-full bg-zinc-700 flex-shrink-0" />
                            )}
                            <div className="truncate">
                                <div className="font-bold truncate">{s.label}</div>
                                <div className="text-[8px] opacity-75 truncate">{s.sub}</div>
                            </div>
                        </div>
                    );
                })}
            </div>
        </div>
    );
}

// ============================================================================
// 5. MAIN APPLICATION COMPONENT
// ============================================================================

export default function App() {
    const apiKey = ''; // Runtime environment automatically injects API key

    // --- Core Entities & Logs State ---
    const [characters, setCharacters] = useState([]);
    const [activeCharId, setActiveCharId] = useState(null);
    const [chatLogs, setChatLogs] = useState({});

    // --- UI & Navigation Modes ---
    const [isCreating, setIsCreating] = useState(true);
    const [rightTab, setRightTab] = useState('stream'); // 'stream' | 'anatomy' | 'codex'
    const [isGenerating, setIsGenerating] = useState(false);
    const [pipelineStage, setPipelineStage] = useState(0);
    const [pipelineMode, setPipelineMode] = useState('turn');
    const [isRerenderingVisual, setIsRerenderingVisual] = useState(false);

    const [inputText, setInputText] = useState('');
    const [audioEnabled, setAudioEnabled] = useState(true);
    const [isPlayingAudio, setIsPlayingAudio] = useState(false);
    const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
    const [errorMsg, setErrorMsg] = useState('');
    const [showHUD, setShowHUD] = useState(true);
    const [isFullViewport, setIsFullViewport] = useState(false);
    const [confirmDeleteId, setConfirmDeleteId] = useState(null);

    // --- Optical Sensory Filter ---
    const [isImageRevealed, setIsImageRevealed] = useState(true);
    const [autoFilterInternal, setAutoFilterInternal] = useState(false);

    // --- Entity Genesis Form State ---
    const [newCharConcept, setNewCharConcept] = useState('');
    const [newCharStyle, setNewCharStyle] = useState(VISUAL_STYLE_PRESETS[0].prompt);
    const [referenceImage, setReferenceImage] = useState(null);

    // --- Spatial & Viewport State ---
    const [viewPerspective, setViewPerspective] = useState('external'); // 'external' | 'internal'
    const [activeExternalImage, setActiveExternalImage] = useState(null);
    const [activeInternalImage, setActiveInternalImage] = useState(null);
    const [currentLocationId, setCurrentLocationId] = useState('outside');

    const audioRef = useRef(null);
    const chatEndRef = useRef(null);
    const fileInputRef = useRef(null);
    const chatInputRef = useRef(null);

    // --- Derived State ---
    const activeChar = useMemo(
        () => characters.find((c) => c.id === activeCharId),
        [characters, activeCharId]
    );

    const currentNode = useMemo(
        () =>
            activeChar?.anatomyGraph?.find((n) => n.id === currentLocationId) || {
                id: 'outside',
                name: 'Outside',
                organType: 'Exterior',
                temperature: 'Ambient',
                isOutside: true,
                depthPercentage: 0,
                connectedTo: []
            },
        [activeChar, currentLocationId]
    );

    const isInside = !currentNode.isOutside;

    useEffect(() => {
        if (chatEndRef.current && rightTab === 'stream') {
            chatEndRef.current.scrollIntoView({ behavior: 'smooth', block: 'end' });
        }
    }, [chatLogs, activeCharId, isGenerating, rightTab]);

    useEffect(() => {
        if (!currentNode.isOutside && autoFilterInternal) {
            setIsImageRevealed(false);
        } else {
            setIsImageRevealed(true);
        }
    }, [currentLocationId, autoFilterInternal, currentNode]);

    useEffect(() => {
        if (!activeCharId) return;
        const logs = chatLogs[activeCharId] || [];
        const lastWithExt = [...logs].reverse().find((l) => l.externalImage);
        const lastWithInt = [...logs].reverse().find((l) => l.internalImage);
        setActiveExternalImage(lastWithExt?.externalImage || activeChar?.avatar || null);
        setActiveInternalImage(lastWithInt?.internalImage || null);
    }, [activeCharId]);

    const handleImageUpload = (e) => {
        const file = e.target.files?.[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onloadend = () => setReferenceImage(reader.result);
        reader.readAsDataURL(file);
    };

    const handleDownloadImage = () => {
        const imgUrl = viewPerspective === 'external' ? activeExternalImage : activeInternalImage;
        if (!imgUrl) return;
        const link = document.createElement('a');
        link.href = imgUrl;
        link.download = `${(activeChar?.name || 'entity').replace(/\s+/g, '_')}_${viewPerspective}.png`;
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
    };

    // ========================================================================
    // EXPRESSIVE NEURAL VOICE SYNTHESIZER (TTS)
    // ========================================================================
    const playTTS = async (text, voiceName, vocalDirection = '') => {
        if (!audioEnabled || !text) return;
        try {
            setIsPlayingAudio(true);
            // Strip **actions** and *actions* so stage directions are never spoken aloud
            const cleanText = text
                .replace(/\*\*[^*]+\*\*/g, ' ')
                .replace(/\*[^*]+\*/g, ' ')
                .replace(/\s+/g, ' ')
                .trim();
            if (!cleanText) {
                setIsPlayingAudio(false);
                return;
            }

            const directedPrompt = vocalDirection
                ? `${vocalDirection}: ${cleanText}`
                : cleanText;

            const res = await fetchWithBackoff(
                `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`,
                {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: directedPrompt }] }],
                        generationConfig: {
                            responseModalities: ['AUDIO'],
                            speechConfig: {
                                voiceConfig: {
                                    prebuiltVoiceConfig: { voiceName: voiceName || 'Zephyr' }
                                }
                            }
                        },
                        model: 'gemini-2.5-flash-preview-tts'
                    })
                },
                2
            );

            const data = await res.json();
            const audioPart = data?.candidates?.[0]?.content?.parts?.[0]?.inlineData;

            if (audioPart?.data) {
                const rateMatch = audioPart.mimeType?.match(/rate=(\d+)/);
                const sampleRate = rateMatch ? parseInt(rateMatch[1], 10) : 24000;
                const wavBlob = pcmToWav(
                    new Int16Array(base64ToArrayBuffer(audioPart.data)),
                    sampleRate
                );
                if (audioRef.current) {
                    audioRef.current.pause();
                    URL.revokeObjectURL(audioRef.current.src);
                }
                audioRef.current = new Audio(URL.createObjectURL(wavBlob));
                audioRef.current.onended = () => setIsPlayingAudio(false);
                audioRef.current.onerror = () => setIsPlayingAudio(false);
                await audioRef.current.play();
            } else {
                setIsPlayingAudio(false);
            }
        } catch (e) {
            console.warn('Vocal synth skipped:', e);
            setIsPlayingAudio(false);
        }
    };

    // ========================================================================
    // 3-AI COLLABORATIVE IMAGE STUDIO
    // AI 1: Style-Locked Art Director -> AI 2: Image Generator -> AI 3: Multimodal Vision Critic
    // ========================================================================
    const renderVisualFrame = async (
        charData,
        isInternal,
        cinematicDirection,
        locationNode,
        refImg = null,
        dangerLevel = 0
    ) => {
        const isSciFi = Boolean(charData.isSciFiOrRobotic);
        const chosenStyle =
            charData.style ||
            'Photorealistic 35mm cinema film still, natural volumetric sunlight, rich organic textures, 8k resolution';

        const genreGuardrail = isSciFi
            ? 'Authentic mechanical/sci-fi design matching character lore.'
            : 'STRICTLY ORGANIC & GENRE-FAITHFUL: NO robots, NO cybernetics, NO neon HUDs, NO sci-fi metal, NO futuristic armor. Natural living skin, fur, scales, cloth, or biological organic tissue only.';

        const lightingMood =
            dangerLevel >= 75
                ? 'dramatic warm crimson and amber shadows, intense atmospheric contrast'
                : dangerLevel >= 40
                ? 'moody volumetric atmospheric haze, warm rim lighting'
                : 'natural balanced lighting, rich surface textures, atmospheric depth';

        const safeDirection = sanitizeVisualPrompt(cinematicDirection, isSciFi);
        const safeChamber = sanitizeVisualPrompt(
            locationNode?.internalPrompt ||
                (isSciFi
                    ? `illuminated interior ${locationNode?.name || 'compartment'}`
                    : `warm natural biological interior of ${locationNode?.name || 'chamber'} with soft organic mucosal walls`),
            isSciFi
        );
        const safeBase = sanitizeVisualPrompt(charData.baseVisualPrompt, isSciFi);
        const safeExternalEnv = sanitizeVisualPrompt(
            locationNode?.externalPrompt || 'natural atmospheric setting',
            isSciFi
        );

        // --- IMAGE AI 1: STYLE-LOCKED ART DIRECTOR & BIOLOGICAL COMPOSER ---
        let refinedPrompt = '';
        try {
            const artDirectorRes = await fetchWithBackoff(
                `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`,
                {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [
                            {
                                parts: [
                                    {
                                        text: `You are Image AI 1: Senior Film Art Director & Visual Style Enforcer.
Write ONE vivid, cohesive, safe-for-work image generation prompt (under 95 words) that STRICTLY obeys the requested Visual Art Style and depicts ${
                                            isInternal && !locationNode.isOutside
                                                ? `an immersive first-person wide-angle interior view deep inside ${charData.name}'s ${locationNode.name} (${locationNode.organType})`
                                                : `a cinematic exterior scene featuring ${charData.name}`
                                        }.

MANDATORY VISUAL ART STYLE (MUST DOMINATE THE MEDIUM & RENDERING):
"${chosenStyle}"

Character Appearance: ${safeBase}
${
    isInternal && !locationNode.isOutside
        ? `Anatomical Interior Architecture: ${safeChamber} (Biological/structural accuracy: show authentic ${locationNode.organType} anatomy, NOT a generic cave or sci-fi hallway!)`
        : `Exterior Environment: ${safeExternalEnv}`
}
Current Scene Moment: ${safeDirection}
Lighting & Mood: ${lightingMood}
Genre Guardrail: ${genreGuardrail}

Return ONLY the final image generation prompt text, nothing else.`
                                    }
                                ]
                            }
                        ],
                        safetySettings: ROLEPLAY_SAFETY_SETTINGS,
                        generationConfig: { temperature: 0.5 }
                    })
                },
                1
            );
            const artData = await artDirectorRes.json();
            const crafted = extractCandidateText(artData);
            if (crafted && crafted.length > 20) {
                refinedPrompt = `[ART STYLE: ${chosenStyle}] ${crafted} ${genreGuardrail} No text, no watermarks, no UI overlays.`;
            }
        } catch (_) {}

        if (!refinedPrompt) {
            refinedPrompt =
                isInternal && !locationNode.isOutside
                    ? `[ART STYLE: ${chosenStyle}] Immersive first-person wide-angle interior view inside the ${locationNode.name} (${locationNode.organType}) of ${charData.name}. ${safeChamber}. ${safeDirection}. ${lightingMood}. ${genreGuardrail} Masterpiece composition, no text.`
                    : `[ART STYLE: ${chosenStyle}] Cinematic shot of ${charData.name}. ${safeBase}. ${safeDirection}. Setting: ${safeExternalEnv}. ${lightingMood}. ${genreGuardrail} Masterpiece composition, no text.`;
        }

        // Helper to invoke Image Generator Model
        const callImageModel = async (modelName, promptText, includeRef = false) => {
            const parts = [{ text: promptText }];
            if (includeRef && refImg && !isInternal) {
                const base64Data = refImg.split(',')[1];
                const mimeType = refImg.split(';')[0].split(':')[1];
                parts.unshift({
                    text: 'Preserve the exact character appearance, species, clothing, and colors from this reference image while rendering in the requested art style:'
                });
                parts.push({ inlineData: { mimeType, data: base64Data } });
            }

            const payload = {
                contents: [{ role: 'user', parts }],
                safetySettings: ROLEPLAY_SAFETY_SETTINGS,
                generationConfig: {
                    responseModalities: ['TEXT', 'IMAGE'],
                    ...(modelName === 'gemini-3.1-flash-image'
                        ? { imageConfig: { aspectRatio: '16:9' } }
                        : {})
                }
            };

            const res = await fetchWithBackoff(
                `https://generativelanguage.googleapis.com/v1beta/models/${modelName}:generateContent?key=${apiKey}`,
                {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                },
                2
            );

            const data = await res.json();
            const imgPart = data?.candidates?.[0]?.content?.parts?.find((p) => p.inlineData?.data);
            if (imgPart?.inlineData?.data) {
                return {
                    dataUrl: `data:${imgPart.inlineData.mimeType || 'image/png'};base64,${imgPart.inlineData.data}`,
                    base64: imgPart.inlineData.data,
                    mimeType: imgPart.inlineData.mimeType || 'image/png'
                };
            }
            return null;
        };

        // --- IMAGE AI 2 (SYNTHESIZER) + IMAGE AI 3 (MULTIMODAL VISION CRITIC) ---
        try {
            const candidate1 = await callImageModel('gemini-3.1-flash-image', refinedPrompt, true);
            if (candidate1) {
                try {
                    const criticRes = await fetchWithBackoff(
                        `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`,
                        {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify({
                                contents: [
                                    {
                                        role: 'user',
                                        parts: [
                                            {
                                                text: `You are Image AI 3: Multimodal Art & Anatomy Critic.
Inspect this generated image for "${charData.name}".
Target Art Style: "${chosenStyle}"
Is Sci-Fi Character: ${isSciFi}
Is Interior Shot: ${isInternal && !locationNode.isOutside}
Target Location: ${locationNode.name} (${locationNode.organType})

Check for TWO critical failures:
1. Does the image violate the requested Art Style (e.g., looks like generic 3D CGI when 2D anime or oil painting was requested)?
2. If Is Sci-Fi is false, does the image accidentally depict robots, cybernetics, metal walls, or sci-fi armor?

Reply strictly in JSON: { "needsRefinement": boolean, "critiqueFix": string }`
                                            },
                                            {
                                                inlineData: {
                                                    mimeType: candidate1.mimeType,
                                                    data: candidate1.base64
                                                }
                                            }
                                        ]
                                    }
                                ],
                                safetySettings: ROLEPLAY_SAFETY_SETTINGS,
                                generationConfig: {
                                    temperature: 0.2,
                                    responseMimeType: 'application/json',
                                    responseSchema: {
                                        type: 'OBJECT',
                                        properties: {
                                            needsRefinement: { type: 'BOOLEAN' },
                                            critiqueFix: { type: 'STRING' }
                                        },
                                        required: ['needsRefinement', 'critiqueFix']
                                    }
                                }
                            })
                        },
                        1
                    );
                    const criticData = await criticRes.json();
                    const verdict = extractJSON(extractCandidateText(criticData));
                    if (verdict?.needsRefinement && verdict.critiqueFix) {
                        const correctedPrompt = `STRICT ART STYLE: ${chosenStyle}. ${refinedPrompt}. CORRECTION: ${verdict.critiqueFix}. ${genreGuardrail}`;
                        const candidate2 = await callImageModel(
                            'gemini-3.1-flash-image',
                            correctedPrompt,
                            true
                        );
                        if (candidate2) return candidate2.dataUrl;
                    }
                } catch (_) {}

                return candidate1.dataUrl;
            }
        } catch (e) {
            console.warn('Primary image gen retrying on fallback:', e);
        }

        // --- GUARANTEED FALLBACKS ---
        try {
            const cleanFallback = isInternal
                ? `[ART STYLE: ${chosenStyle}] Wide-angle atmospheric interior view inside a warm natural organic chamber, soft mucosal folds, warm volumetric light rays, glistening surfaces, ${genreGuardrail}`
                : `[ART STYLE: ${chosenStyle}] Cinematic portrait of ${safeBase}, natural lighting, rich textures, ${genreGuardrail}`;
            const tier2 = await callImageModel('gemini-3.1-flash-image', cleanFallback, false);
            if (tier2) return tier2.dataUrl;
        } catch (_) {}

        try {
            const tier3 = await callImageModel('gemini-3.1-flash-lite-image', refinedPrompt, false);
            if (tier3) return tier3.dataUrl;
        } catch (_) {}

        return null;
    };

    const handleRerenderViewport = async () => {
        if (!activeChar || isRerenderingVisual || isGenerating) return;
        setIsRerenderingVisual(true);
        try {
            const latest = chatLogs[activeCharId]?.slice(-1)[0];
            const sceneDesc =
                latest?.visualDirector ||
                activeChar.initialExternalScene ||
                `Natural view of ${activeChar.name}`;
            const danger = latest?.dangerLevel || 0;

            if (viewPerspective === 'internal' && isInside) {
                const newInt = await renderVisualFrame(
                    activeChar,
                    true,
                    sceneDesc,
                    currentNode,
                    null,
                    danger
                );
                if (newInt) setActiveInternalImage(newInt);
            } else {
                const newExt = await renderVisualFrame(
                    activeChar,
                    false,
                    sceneDesc,
                    currentNode,
                    referenceImage,
                    danger
                );
                if (newExt) setActiveExternalImage(newExt);
            }
        } finally {
            setIsRerenderingVisual(false);
        }
    };

    // ========================================================================
    // SEGMENTED MULTI-AI GENESIS PIPELINE
    // Agent 1: Deep Psychology & Dialogue Persona -> Agent 2: Comparative Anatomist -> Agent 3: 3-AI Image Studio
    // ========================================================================
    const generateCharacter = async (e) => {
        if (e) e.preventDefault();
        if (!newCharConcept.trim() || isGenerating) return;

        setIsGenerating(true);
        setPipelineMode('genesis');
        setPipelineStage(1);
        setErrorMsg('');
        setActiveExternalImage(null);
        setActiveInternalImage(null);

        try {
            // --- GENESIS AGENT 1: Deep Character Psychology & Authentic Voice Architect ---
            const agent1Parts = [
                {
                    text: `You are Genesis Agent 1: Master Character Psychologist, Lore Historian & Dialogue Architect.
Analyze this character concept: "${newCharConcept}".

CRITICAL CHARACTER & REALISM RULES:
1. GENRE AUTHENTICITY:
   - DO NOT inject sci-fi, robotic, cybernetic, or cosmic traits unless explicitly requested!
   - Classify 'speciesCategory' accurately into one of: "human_giant", "mammal_beast", "dragon_reptile", "marine_leviathan", "fantasy_creature", or "robot_mech".
   - Set 'isSciFiOrRobotic' to true ONLY if 'speciesCategory' is "robot_mech" or explicitly sci-fi.
2. BELIEVABLE, NUANCED PERSONALITY & REALISTIC TALK:
   - Never make them talk like a generic AI assistant or theatrical cardboard villain.
   - Define their exact 'dialogueStyleGuide': sentence length, slang/formality, verbal habits, humor, emotional vulnerabilities, and how they actually talk in casual conversation.
   - IMPORTANT FORMATTING RULE: Physical actions and gestures MUST always be wrapped in double asterisks like **leans down with a curious tilt of the head**, NEVER single asterisks.
3. CANON ACCURACY:
   - If the concept references a known character (e.g., Bowser, Toothless, Godzilla, Lady Dimitrescu, Kirby, Shrek), USE GOOGLE SEARCH to retrieve authentic canon appearance, temperament, and voice mannerisms.

Return strict JSON matching the schema.`
                }
            ];

            if (referenceImage) {
                const base64Data = referenceImage.split(',')[1];
                const mimeType = referenceImage.split(';')[0].split(':')[1];
                agent1Parts.unshift({ inlineData: { mimeType, data: base64Data } });
                agent1Parts[1].text =
                    `Carefully analyze this reference image—preserve the character's exact species, realistic appearance, clothing, colors, and setting—and combine it with: "${newCharConcept}".\n\n` +
                    agent1Parts[1].text;
            }

            const agent1Res = await fetchWithBackoff(
                `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`,
                {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: agent1Parts }],
                        tools: [{ google_search: {} }],
                        safetySettings: ROLEPLAY_SAFETY_SETTINGS,
                        generationConfig: {
                            temperature: 0.72,
                            responseMimeType: 'application/json',
                            responseSchema: {
                                type: 'OBJECT',
                                properties: {
                                    name: { type: 'STRING' },
                                    archetypeTag: { type: 'STRING' },
                                    speciesCategory: {
                                        type: 'STRING',
                                        enum: [
                                            'human_giant',
                                            'mammal_beast',
                                            'dragon_reptile',
                                            'marine_leviathan',
                                            'fantasy_creature',
                                            'robot_mech'
                                        ]
                                    },
                                    isSciFiOrRobotic: { type: 'BOOLEAN' },
                                    dna: {
                                        type: 'STRING',
                                        description: 'Deep psychological profile, temperament, quirks, physical build, and lore'
                                    },
                                    dialogueStyleGuide: {
                                        type: 'STRING',
                                        description: 'Specific rules for how this character speaks: cadence, vocabulary, emotional tone, and 2 example lines'
                                    },
                                    baseVisualPrompt: {
                                        type: 'STRING',
                                        description: 'Detailed, genre-accurate physical appearance description'
                                    },
                                    voice: {
                                        type: 'STRING',
                                        enum: ['Aoede', 'Puck', 'Charon', 'Kore', 'Fenrir', 'Leda', 'Zephyr']
                                    },
                                    voiceDirection: { type: 'STRING' },
                                    greeting: {
                                        type: 'STRING',
                                        description: 'Natural, warm, deeply in-character opening dialogue upon noticing the player (dialogue only, no stage directions)'
                                    },
                                    initialAction: {
                                        type: 'STRING',
                                        description: 'Grounded physical action formatted with **double asterisks** like **shifts weight and blinks slowly**'
                                    },
                                    initialExternalScene: {
                                        type: 'STRING',
                                        description: 'Cinematic visual description of the opening scene'
                                    }
                                },
                                required: [
                                    'name',
                                    'archetypeTag',
                                    'speciesCategory',
                                    'isSciFiOrRobotic',
                                    'dna',
                                    'dialogueStyleGuide',
                                    'baseVisualPrompt',
                                    'voice',
                                    'voiceDirection',
                                    'greeting',
                                    'initialAction',
                                    'initialExternalScene'
                                ]
                            }
                        }
                    })
                }
            );

            const agent1Data = await agent1Res.json();
            const personaSpec = extractJSON(extractCandidateText(agent1Data));

            // --- GENESIS AGENT 2: Comparative Anatomist & Biological Tract Engineer ---
            setPipelineStage(2);
            const agent2Res = await fetchWithBackoff(
                `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`,
                {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [
                            {
                                parts: [
                                    {
                                        text: `You are Genesis Agent 2: Comparative Anatomist & Structural Topology Engineer.
Design a biologically/structurally accurate 5-node interior map tailored specifically to "${personaSpec.name}" (Species Category: "${personaSpec.speciesCategory}").
Character Profile: "${personaSpec.dna}"

CRITICAL ANATOMICAL ACCURACY RULES:
- DO NOT connect Stomach to Heart! Real digestive tracts go: Outside -> Mouth/Maw -> Throat/Gullet -> Stomach (or Crop -> Stomach) -> Intestines (or Lower Tract)!
- Tailor the exact organ names and descriptions to the species:
  * If "human_giant" or "mammal_beast": Outside -> Mouth -> Throat -> Stomach -> Intestines.
  * If "dragon_reptile": Outside -> Maw -> Gullet -> Crop -> Stomach -> Intestines (or Ember Furnace).
  * If "marine_leviathan": Outside -> Maw -> Throat -> Forestomach -> Main Stomach -> Intestines.
  * If "robot_mech": Outside -> Intake Hatch -> Transfer Chute -> Containment Bay -> Reactor Core.
  * If "fantasy_creature": Tailor to their unique biology (e.g., Viscous Mantle, Luminous Core, etc.).
- Every node MUST include: 'id', 'name', 'organType' (e.g. "Oral Cavity", "Gastric Chamber", "Intestinal Tract"), 'temperature' (e.g. "37.5°C Warm"), 'isOutside', 'depthPercentage' (0 to 98), 'connectedTo', 'internalPrompt', and 'externalPrompt'.
- Keep 'internalPrompt' 100% faithful to the character's true biology (${
                                            personaSpec.isSciFiOrRobotic
                                                ? 'mechanical/sci-fi architecture'
                                                : 'natural living organic tissue—NO sci-fi or robotic details'
                                        }).

Return strict JSON.`
                                    }
                                ]
                            }
                        ],
                        safetySettings: ROLEPLAY_SAFETY_SETTINGS,
                        generationConfig: {
                            temperature: 0.5,
                            responseMimeType: 'application/json',
                            responseSchema: {
                                type: 'OBJECT',
                                properties: {
                                    anatomyGraph: {
                                        type: 'ARRAY',
                                        items: {
                                            type: 'OBJECT',
                                            properties: {
                                                id: { type: 'STRING' },
                                                name: { type: 'STRING' },
                                                organType: { type: 'STRING' },
                                                temperature: { type: 'STRING' },
                                                isOutside: { type: 'BOOLEAN' },
                                                depthPercentage: { type: 'NUMBER' },
                                                connectedTo: { type: 'ARRAY', items: { type: 'STRING' } },
                                                internalPrompt: { type: 'STRING' },
                                                externalPrompt: { type: 'STRING' }
                                            },
                                            required: [
                                                'id',
                                                'name',
                                                'organType',
                                                'temperature',
                                                'isOutside',
                                                'depthPercentage',
                                                'connectedTo',
                                                'internalPrompt',
                                                'externalPrompt'
                                            ]
                                        }
                                    }
                                },
                                required: ['anatomyGraph']
                            }
                        }
                    })
                }
            );

            const agent2Data = await agent2Res.json();
            const topologySpec = extractJSON(extractCandidateText(agent2Data));
            const normalizedGraph = normalizeAnatomyGraph(
                topologySpec.anatomyGraph,
                personaSpec.speciesCategory
            );

            // --- GENESIS AGENT 3: 3-AI Style-Locked Image Studio ---
            setPipelineStage(3);
            const charProfile = {
                ...personaSpec,
                style: newCharStyle,
                anatomyGraph: normalizedGraph
            };

            const outsideNode = normalizedGraph.find((n) => n.id === 'outside');
            const extImg = await renderVisualFrame(
                charProfile,
                false,
                charProfile.initialExternalScene,
                outsideNode,
                referenceImage,
                0
            );

            const initialPlayerState = {
                physicalCondition: 'Uninjured // Steady',
                psychologicalState: 'Composed',
                trustDynamics: { score: 0, description: 'First encounter; sizing each other up.' },
                keyMemories: [`Encountered ${charProfile.name} at ${outsideNode.name}.`]
            };

            const newChar = {
                id: Date.now().toString(),
                ...charProfile,
                avatar: extImg || referenceImage || null,
                playerStateSummary: initialPlayerState
            };

            const initialLog = {
                role: 'model',
                spokenText: charProfile.greeting,
                actionText: charProfile.initialAction,
                visceralSensation: `${charProfile.name} notices your presence nearby.`,
                internalMonologue: 'Sizing up this newcomer...',
                vocalEmotion: charProfile.voiceDirection,
                location: outsideNode.name,
                playerLocation: 'outside',
                externalImage: extImg,
                internalImage: null,
                dangerLevel: 0,
                environmentStatus: 'Calm surroundings',
                suggestedActions: [
                    `**waves hello with a friendly smile** Hey there! Mind if I talk with you for a minute?`,
                    `**steps a little closer and looks up** You're quite a sight up close.`,
                    `**leans against a nearby rock casually** So, what have you been up to today?`
                ]
            };

            setCharacters((prev) => [...prev, newChar]);
            setActiveCharId(newChar.id);
            setCurrentLocationId('outside');
            setViewPerspective('external');
            setRightTab('stream');
            setChatLogs((prev) => ({ ...prev, [newChar.id]: [initialLog] }));
            setActiveExternalImage(extImg);
            setActiveInternalImage(null);
            setIsCreating(false);
            setNewCharConcept('');
            setReferenceImage(null);

            await playTTS(charProfile.greeting, charProfile.voice, charProfile.voiceDirection);
        } catch (err) {
            console.error('Genesis Error:', err);
            setErrorMsg('Character creation interrupted. Please refine your prompt and try again.');
        } finally {
            setIsGenerating(false);
            setPipelineStage(0);
        }
    };

    // ========================================================================
    // SEGMENTED 4-STAGE INTERACTION PIPELINE (WITH 2-TIER RECOVERY)
    // ========================================================================
    const handleChat = async (
        e,
        customActionText = null,
        characterEventTargetNodeId = null
    ) => {
        if (e) e.preventDefault();
        const isCharacterTriggeredEvent = Boolean(characterEventTargetNodeId && !customActionText);
        const userInput = customActionText || inputText;

        if (!userInput?.trim() && !isCharacterTriggeredEvent) return;
        if (isGenerating || !activeChar) return;

        setInputText('');
        setErrorMsg('');
        setRightTab('stream');

        const prevLogs = chatLogs[activeCharId] || [];
        const previousDanger = prevLogs.slice(-1)[0]?.dangerLevel || 0;
        const targetEventNode = characterEventTargetNodeId
            ? activeChar.anatomyGraph.find((n) => n.id === characterEventTargetNodeId)
            : null;

        if (isCharacterTriggeredEvent && targetEventNode) {
            setChatLogs((prev) => ({
                ...prev,
                [activeCharId]: [
                    ...(prev[activeCharId] || []),
                    {
                        role: 'event',
                        text: `Scene Event Triggered → Toward ${targetEventNode.name} (${targetEventNode.organType})`
                    }
                ]
            }));
        } else {
            setChatLogs((prev) => ({
                ...prev,
                [activeCharId]: [
                    ...(prev[activeCharId] || []),
                    { role: 'user', text: userInput, location: currentNode.name }
                ]
            }));
        }

        const parsedUser = parseRoleplayInput(userInput);

        setIsGenerating(true);
        setPipelineMode('turn');
        setPipelineStage(1);

        try {
            const allNodesStr = (activeChar.anatomyGraph || [])
                .map(
                    (n) =>
                        `id: "${n.id}" | name: "${n.name}" (${n.organType}, ${n.temperature}) | ${
                            n.isOutside ? 'OUTSIDE' : `INSIDE (${n.depthPercentage}% depth)`
                        }`
                )
                .join('\n');

            const defaultState = {
                physicalCondition: 'Steady',
                psychologicalState: 'Composed',
                trustDynamics: { score: 0, description: 'Neutral' },
                keyMemories: []
            };
            const persistentState = activeChar.playerStateSummary || defaultState;
            const memoryDigest = (persistentState.keyMemories || []).slice(-12).join(' | ');

            const recentHistoryText = prevLogs
                .filter((l) => l.role !== 'event')
                .slice(-10)
                .map((l) =>
                    l.role === 'user'
                        ? `Player (at ${l.location}): ${l.text}`
                        : `${activeChar.name} (at ${l.location}): ${l.actionText ? `${l.actionText} ` : ''}"${l.spokenText}"`
                )
                .join('\n');

            const unifiedTurnPrompt = `You are "${activeChar.name}" (Species: ${activeChar.speciesCategory || 'character'}) in an interactive creative fiction roleplay.
Embody this character completely as a living, breathing individual—NEVER break character or act like an AI assistant.

Character Psychology & Lore: "${activeChar.dna}"
Exact Dialogue & Speech Style Guide: "${activeChar.dialogueStyleGuide || 'Natural, grounded, emotionally authentic conversation'}"
Current Player Location: "${currentNode.id}" (${currentNode.name} - ${currentNode.organType}, ${
                currentNode.isOutside ? 'OUTSIDE' : 'INSIDE'
            })
Previous Risk Level: ${previousDanger}%
Trust Bond Score: ${persistentState.trustDynamics?.score ?? 0} (-100 to +100, ${persistentState.trustDynamics?.description || 'Neutral'})
Remembered Moments: ${memoryDigest || 'None yet'}

Anatomical Map:
${allNodesStr}

Recent Conversation Transcript:
${recentHistoryText || '(Opening of scene)'}

${
    isCharacterTriggeredEvent && targetEventNode
        ? `SCENE TRANSITION TRIGGER toward "${targetEventNode.name}" (${targetEventNode.organType}, id: "${targetEventNode.id}").
The player NEVER teleports! "${activeChar.name}" drives or attempts this transition organically in-character:
- 'accidental': ${activeChar.name} yawns, laughs, tilts their head, shifts posture, or slips so the player accidentally slides into "${targetEventNode.name}" (or pops back out).
- 'intentional': ${activeChar.name} deliberately scoops the player up, swallows/peristalsis moves them toward "${targetEventNode.name}", or lets them out.
- 'failed_attempt': ${activeChar.name} hiccups, hesitates, or doesn't manage to move them all the way—leaving them at "${currentNode.id}".
Set 'isConversationalTurn' to false.`
        : `Player's Latest Message (Note: **double asterisks** mark physical actions):
- Player Physical Actions (**...**): ${parsedUser.actions.length > 0 ? parsedUser.actions.map((a) => `**${a}**`).join(' ') : 'None (purely talking)'}
- Player Spoken Words: ${parsedUser.speech ? `"${parsedUser.speech}"` : '(Silent physical action)'}

RULES FOR THIS TURN:
1. If the player is simply talking, joking, or asking questions without moving into/out of an organ, keep 'targetNodeId' as "${currentNode.id}", set 'transitionOutcome' to "stayed", and set 'isConversationalTurn' to true.
2. Directly reply to what the player just said or did! Match your Dialogue Style Guide with natural cadence, contractions, humor, or warmth.
3. Wrap all physical gestures/actions in 'actionText' using **double asterisks** like **tilts head and smiles warmly** (NEVER single asterisks).
4. Write ONLY spoken words in 'spokenText'.
5. Provide 3 fun, context-aware 'suggestedActions' for the player mixing **double-asterisk actions** and dialogue.`
}

Respond strictly in JSON matching the schema.`;

            let turnResult = null;

            // --- TIER 1: PRIMARY STRUCTURED SEGMENTED REASONING ---
            try {
                const primaryRes = await fetchWithBackoff(
                    `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`,
                    {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({
                            contents: [{ parts: [{ text: unifiedTurnPrompt }] }],
                            safetySettings: ROLEPLAY_SAFETY_SETTINGS,
                            generationConfig: {
                                temperature: 0.88,
                                responseMimeType: 'application/json',
                                responseSchema: {
                                    type: 'OBJECT',
                                    properties: {
                                        targetNodeId: { type: 'STRING' },
                                        isConversationalTurn: { type: 'BOOLEAN' },
                                        transitionOutcome: {
                                            type: 'STRING',
                                            enum: [
                                                'accidental',
                                                'intentional',
                                                'failed_attempt',
                                                'stayed'
                                            ]
                                        },
                                        eventCause: { type: 'STRING' },
                                        visceralSensation: { type: 'STRING' },
                                        dangerLevel: { type: 'NUMBER' },
                                        environmentStatus: { type: 'STRING' },
                                        physicalCondition: { type: 'STRING' },
                                        psychologicalState: { type: 'STRING' },
                                        trustScore: { type: 'NUMBER' },
                                        trustDescription: { type: 'STRING' },
                                        newMemory: { type: 'STRING' },
                                        internalMonologue: { type: 'STRING' },
                                        actionText: { type: 'STRING' },
                                        spokenText: { type: 'STRING' },
                                        vocalEmotion: { type: 'STRING' },
                                        suggestedActions: {
                                            type: 'ARRAY',
                                            items: { type: 'STRING' }
                                        }
                                    },
                                    required: [
                                        'targetNodeId',
                                        'isConversationalTurn',
                                        'transitionOutcome',
                                        'eventCause',
                                        'visceralSensation',
                                        'dangerLevel',
                                        'environmentStatus',
                                        'physicalCondition',
                                        'psychologicalState',
                                        'trustScore',
                                        'trustDescription',
                                        'internalMonologue',
                                        'actionText',
                                        'spokenText',
                                        'vocalEmotion',
                                        'suggestedActions'
                                    ]
                                }
                            }
                        })
                    },
                    2
                );
                const primaryData = await primaryRes.json();
                turnResult = extractJSON(extractCandidateText(primaryData));
            } catch (primaryErr) {
                console.warn('Primary turn model failed, engaging Tier 2 fallback:', primaryErr);

                // --- TIER 2: AUTOMATIC FALLBACK RECOVERY ---
                const fallbackRes = await fetchWithBackoff(
                    `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${apiKey}`,
                    {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({
                            contents: [
                                {
                                    parts: [
                                        {
                                            text: `${unifiedTurnPrompt}

Return a valid JSON object with keys: "targetNodeId" (default "${currentNode.id}"), "isConversationalTurn" (boolean), "transitionOutcome" ("stayed" | "accidental" | "intentional" | "failed_attempt"), "eventCause" (string), "visceralSensation" (string), "dangerLevel" (number), "environmentStatus" (string), "physicalCondition" (string), "psychologicalState" (string), "trustScore" (number), "trustDescription" (string), "newMemory" (string), "internalMonologue" (string), "actionText" (string with **double asterisks**), "spokenText" (string), "vocalEmotion" (string), "suggestedActions" (array of 3 strings).`
                                        }
                                    ]
                                }
                            ],
                            safetySettings: ROLEPLAY_SAFETY_SETTINGS,
                            generationConfig: {
                                temperature: 0.85,
                                responseMimeType: 'application/json'
                            }
                        })
                    },
                    1
                );
                const fallbackData = await fallbackRes.json();
                turnResult = extractJSON(extractCandidateText(fallbackData));
            }

            setPipelineStage(2);

            let updatedChar = { ...activeChar };
            const updatedMemories = [...(persistentState.keyMemories || [])];
            if (turnResult.newMemory && turnResult.newMemory.trim().length > 3) {
                updatedMemories.push(turnResult.newMemory.trim());
            }

            updatedChar.playerStateSummary = {
                physicalCondition:
                    turnResult.physicalCondition || persistentState.physicalCondition,
                psychologicalState:
                    turnResult.psychologicalState || persistentState.psychologicalState,
                trustDynamics: {
                    score: Math.max(
                        -100,
                        Math.min(
                            100,
                            turnResult.trustScore ?? persistentState.trustDynamics?.score ?? 0
                        )
                    ),
                    description:
                        turnResult.trustDescription ||
                        persistentState.trustDynamics?.description ||
                        'Neutral'
                },
                keyMemories: updatedMemories
            };

            setCharacters((prev) =>
                prev.map((c) => (c.id === activeCharId ? updatedChar : c))
            );

            const nextNodeId = updatedChar.anatomyGraph.some(
                (n) => n.id === turnResult.targetNodeId
            )
                ? turnResult.targetNodeId
                : currentLocationId;
            const nextNode =
                updatedChar.anatomyGraph.find((n) => n.id === nextNodeId) || currentNode;
            const clampedDanger = Math.max(
                0,
                Math.min(100, Math.round(turnResult.dangerLevel ?? previousDanger))
            );

            setCurrentLocationId(nextNodeId);
            if (nextNode.isOutside) {
                setViewPerspective('external');
            } else {
                setViewPerspective('internal');
            }

            const sceneSummary = `${turnResult.eventCause || 'Ongoing interaction'}. ${
                turnResult.actionText || ''
            }`;
            const turnMsgId = `${Date.now()}-${Math.random().toString(36).slice(2, 7)}`;

            const modelEntry = {
                id: turnMsgId,
                role: 'model',
                isConversationalTurn: Boolean(turnResult.isConversationalTurn),
                transitionOutcome: turnResult.transitionOutcome || 'stayed',
                eventCause: turnResult.eventCause || '',
                visceralSensation: turnResult.visceralSensation || '',
                internalMonologue: turnResult.internalMonologue || '',
                actionText: turnResult.actionText || '',
                spokenText: turnResult.spokenText || '...',
                vocalEmotion: turnResult.vocalEmotion || updatedChar.voiceDirection || '',
                visualDirector: sceneSummary,
                playerLocation: nextNodeId,
                location: nextNode.name,
                dangerLevel: clampedDanger,
                environmentStatus: turnResult.environmentStatus || 'Calm surroundings',
                suggestedActions: Array.isArray(turnResult.suggestedActions)
                    ? turnResult.suggestedActions.slice(0, 3)
                    : [],
                externalImage: activeExternalImage,
                internalImage: activeInternalImage
            };

            // Deliver dialogue immediately so conversation feels snappy and responsive
            setChatLogs((prev) => ({
                ...prev,
                [activeCharId]: [...(prev[activeCharId] || []), modelEntry]
            }));

            // ----------------------------------------------------------------
            // STAGE 3: 3-AI COLLABORATIVE IMAGE STUDIO (Non-Blocking Frame Update)
            // ----------------------------------------------------------------
            setPipelineStage(3);
            try {
                let extImg = null;
                let intImg = null;

                if (nextNode.isOutside) {
                    extImg = await renderVisualFrame(
                        updatedChar,
                        false,
                        sceneSummary,
                        nextNode,
                        referenceImage,
                        clampedDanger
                    );
                } else {
                    intImg = await renderVisualFrame(
                        updatedChar,
                        true,
                        `${turnResult.visceralSensation || ''}. ${sceneSummary}`,
                        nextNode,
                        null,
                        clampedDanger
                    );
                }

                if (extImg) setActiveExternalImage(extImg);
                if (intImg) setActiveInternalImage(intImg);

                if (extImg || intImg) {
                    setChatLogs((prev) => ({
                        ...prev,
                        [activeCharId]: (prev[activeCharId] || []).map((entry) =>
                            entry.id === turnMsgId
                                ? {
                                      ...entry,
                                      externalImage: extImg || entry.externalImage,
                                      internalImage: intImg || entry.internalImage
                                  }
                                : entry
                        )
                    }));
                }
            } catch (imgErr) {
                console.warn('Non-blocking visual frame update skipped:', imgErr);
            }

            // ----------------------------------------------------------------
            // STAGE 4: EXPRESSIVE VOCAL SYNTHESIS
            // ----------------------------------------------------------------
            setPipelineStage(4);
            await playTTS(
                modelEntry.spokenText,
                updatedChar.voice,
                modelEntry.vocalEmotion
            );
        } catch (err) {
            console.error('Turn Pipeline Error:', err);
            setErrorMsg(
                err?.message?.includes('filtered')
                    ? err.message
                    : 'Connection hiccup while relaying your message. Please try sending again.'
            );
            if (!isCharacterTriggeredEvent) {
                setChatLogs((prev) => {
                    const logs = prev[activeCharId] || [];
                    return { ...prev, [activeCharId]: logs.slice(0, -1) };
                });
            }
        } finally {
            setIsGenerating(false);
            setPipelineStage(0);
        }
    };

    const handleDeleteEntity = (id) => {
        if (confirmDeleteId !== id) {
            setConfirmDeleteId(id);
            setTimeout(() => setConfirmDeleteId(null), 3500);
            return;
        }
        setConfirmDeleteId(null);
        setCharacters((prev) => {
            const remaining = prev.filter((c) => c.id !== id);
            if (activeCharId === id) {
                if (remaining.length > 0) {
                    setActiveCharId(remaining[0].id);
                    setCurrentLocationId('outside');
                } else {
                    setActiveCharId(null);
                    setIsCreating(true);
                }
            }
            return remaining;
        });
        setChatLogs((prev) => {
            const copy = { ...prev };
            delete copy[id];
            return copy;
        });
    };

    // --- Computed HUD & Traversal Helpers ---
    const currentDisplayImage =
        viewPerspective === 'external'
            ? activeExternalImage
            : activeInternalImage || activeExternalImage;

    const latestLog = chatLogs[activeCharId]?.slice(-1)[0];
    const currentDanger = latestLog?.dangerLevel || 0;
    const currentEnv = latestLog?.environmentStatus || 'Calm Surroundings';
    const isDigested = currentDanger >= 100;

    const memoryState = activeChar?.playerStateSummary || {};
    const trustScore =
        typeof memoryState.trustDynamics?.score === 'number'
            ? memoryState.trustDynamics.score
            : 0;

    const depthPercentage = currentNode?.depthPercentage || 0;
    const connectedNodes =
        activeChar?.anatomyGraph?.filter(
            (n) =>
                currentNode?.connectedTo.includes(n.id) ||
                n.connectedTo.includes(currentNode?.id)
        ) || [];

    const deeperNode = useMemo(() => {
        if (!activeChar?.anatomyGraph) return null;
        const sorted = [...activeChar.anatomyGraph].sort(
            (a, b) => (a.depthPercentage || 0) - (b.depthPercentage || 0)
        );
        const currIdx = sorted.findIndex((n) => n.id === currentLocationId);
        return currIdx >= 0 && currIdx < sorted.length - 1 ? sorted[currIdx + 1] : null;
    }, [activeChar, currentLocationId]);

    const shallowerNode = useMemo(() => {
        if (!activeChar?.anatomyGraph) return null;
        const sorted = [...activeChar.anatomyGraph].sort(
            (a, b) => (a.depthPercentage || 0) - (b.depthPercentage || 0)
        );
        const currIdx = sorted.findIndex((n) => n.id === currentLocationId);
        return currIdx > 0 ? sorted[currIdx - 1] : null;
    }, [activeChar, currentLocationId]);

    const dynamicSuggestions = latestLog?.suggestedActions || [];
    const themeColor = isInside ? 'rose' : 'cyan';

    // Helper to insert or wrap **action** markers in the chat input bar
    const handleInsertActionSyntax = () => {
        const el = chatInputRef.current;
        if (!el) {
            setInputText((prev) => (prev ? `${prev} **action** ` : '**action** '));
            return;
        }
        const start = el.selectionStart ?? inputText.length;
        const end = el.selectionEnd ?? inputText.length;
        const selected = inputText.slice(start, end);
        const replacement = selected ? `**${selected}**` : '****';
        const updated = inputText.slice(0, start) + replacement + inputText.slice(end);
        setInputText(updated);
        requestAnimationFrame(() => {
            el.focus();
            const cursorPos = selected ? start + replacement.length : start + 2;
            el.setSelectionRange(cursorPos, cursorPos);
        });
    };

    return (
        <div className="h-screen w-screen bg-[#020205] text-slate-100 flex flex-col md:flex-row overflow-hidden font-sans selection:bg-violet-500/40 relative">
            {/* Subtle Film Grain Overlay */}
            <div className="absolute inset-0 pointer-events-none opacity-[0.025] mix-blend-screen z-50 bg-[url('data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI0MCIgaGVpZ2h0PSI0MCI+PGZpbHRlciBpZD0ibiI+PGZlVHVyYnVsZW5jZSB0eXBlPSJmcmFjdGFsTm9pc2UiIGJhc2VGcmVxdWVuY3k9IjAuOSIgbnVtT2N0YXZlcz0iNCIgc3RpdGNoVGlsZXM9InN0aXRjaCIvPjwvZmlsdGVyPjxyZWN0IHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiIGZpbHRlcj0idXJsKCNuKSIgb3BhY2l0eT0iMC42Ii8+PC9zdmc+')]" />

            {/* Mobile Top Bar */}
            <div className="md:hidden flex items-center justify-between px-4 py-3 bg-black/95 border-b border-white/10 z-50 backdrop-blur-2xl">
                <div className="flex items-center gap-2.5">
                    <RadioTower className="text-violet-400 w-5 h-5 drop-shadow-[0_0_8px_rgba(139,92,246,0.9)]" />
                    <span className="font-black tracking-[0.2em] uppercase text-xs text-zinc-100">
                        AEGIS VI
                    </span>
                </div>
                <button
                    onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
                    className="text-zinc-300 hover:text-white p-2 rounded-xl bg-white/5"
                >
                    {mobileMenuOpen ? <X size={18} /> : <Menu size={18} />}
                </button>
            </div>

            {/* Left Navigation Rail */}
            <header
                className={`${
                    mobileMenuOpen ? 'flex' : 'hidden'
                } md:flex absolute md:relative z-40 w-full md:w-[88px] h-[calc(100vh-53px)] md:h-full bg-[#040409]/95 backdrop-blur-3xl border-r border-white/10 flex-col items-center py-5 gap-5 shadow-2xl`}
            >
                <div
                    className="hidden md:flex flex-col items-center gap-1.5 cursor-pointer group"
                    title="AEGIS VI Comparative Biology & 3-AI Image Engine"
                >
                    <div className="p-3 rounded-2xl bg-gradient-to-br from-violet-600/25 to-cyan-500/20 ring-1 ring-violet-400/40 shadow-[0_0_24px_rgba(139,92,246,0.35)] group-hover:scale-105 transition-transform">
                        <Activity className="text-violet-300 w-6 h-6 animate-pulse" />
                    </div>
                    <span className="text-[9px] font-mono font-bold tracking-widest text-zinc-500">
                        AEGIS·VI
                    </span>
                </div>

                <div className="w-8 h-[1px] bg-white/10 hidden md:block" />

                {/* Active Entities Roster */}
                <div className="flex flex-row md:flex-col gap-3.5 overflow-x-auto md:overflow-y-auto px-4 md:px-0 w-full items-center custom-scrollbar py-1">
                    {characters.map((c) => {
                        const isSelected = activeCharId === c.id && !isCreating;
                        return (
                            <div key={c.id} className="relative group flex-shrink-0">
                                <button
                                    onClick={() => {
                                        setActiveCharId(c.id);
                                        setIsCreating(false);
                                        setMobileMenuOpen(false);
                                        const lastLoc =
                                            chatLogs[c.id]?.slice(-1)[0]?.playerLocation ||
                                            'outside';
                                        setCurrentLocationId(lastLoc);
                                        setViewPerspective(
                                            lastLoc === 'outside' ? 'external' : 'internal'
                                        );
                                    }}
                                    title={c.name}
                                    className={`w-[52px] h-[52px] rounded-2xl overflow-hidden transition-all duration-300 relative ${
                                        isSelected
                                            ? 'shadow-[0_0_25px_rgba(139,92,246,0.75)] scale-105 ring-2 ring-violet-400 ring-offset-2 ring-offset-[#040409]'
                                            : 'bg-white/5 hover:bg-white/10 opacity-65 hover:opacity-100 ring-1 ring-white/10'
                                    }`}
                                >
                                    {c.avatar ? (
                                        <img
                                            src={c.avatar}
                                            className="w-full h-full object-cover"
                                            alt={c.name}
                                        />
                                    ) : (
                                        <div className="w-full h-full flex items-center justify-center font-black text-base text-zinc-300">
                                            {c.name[0]}
                                        </div>
                                    )}
                                </button>
                            </div>
                        );
                    })}

                    <button
                        onClick={() => {
                            setIsCreating(true);
                            setMobileMenuOpen(false);
                        }}
                        title="Create New Character"
                        className={`flex-shrink-0 w-[52px] h-[52px] flex items-center justify-center rounded-2xl transition-all duration-300 ${
                            isCreating
                                ? 'text-cyan-300 bg-cyan-500/20 shadow-[0_0_24px_rgba(34,211,238,0.45)] scale-105 ring-2 ring-cyan-400 ring-offset-2 ring-offset-[#040409]'
                                : 'text-zinc-400 hover:text-white bg-white/[0.04] hover:bg-white/10 ring-1 ring-white/15'
                        }`}
                    >
                        <Plus strokeWidth={2.5} className="w-5 h-5" />
                    </button>
                </div>

                {/* Global System Toggles */}
                <div className="mt-auto flex flex-row md:flex-col gap-3">
                    <button
                        onClick={() => setAutoFilterInternal(!autoFilterInternal)}
                        title={
                            autoFilterInternal
                                ? 'Optional Interior Blur Shield: ON'
                                : 'Optional Interior Blur Shield: OFF'
                        }
                        className={`w-11 h-11 flex items-center justify-center rounded-xl transition-all ${
                            autoFilterInternal
                                ? 'bg-emerald-500/20 text-emerald-300 ring-1 ring-emerald-500/50 shadow-[0_0_16px_rgba(16,185,129,0.25)]'
                                : 'ring-1 ring-white/10 text-zinc-400 hover:bg-white/10 hover:text-white'
                        }`}
                    >
                        {autoFilterInternal ? <ShieldAlert size={19} /> : <Eye size={19} />}
                    </button>
                    <button
                        onClick={() => {
                            if (audioEnabled && audioRef.current) {
                                audioRef.current.pause();
                                setIsPlayingAudio(false);
                            }
                            setAudioEnabled(!audioEnabled);
                        }}
                        title={audioEnabled ? 'Neural Voice TTS: ON' : 'Neural Voice TTS: OFF'}
                        className={`w-11 h-11 flex items-center justify-center rounded-xl transition-all ${
                            audioEnabled
                                ? 'bg-violet-500/20 text-violet-300 ring-1 ring-violet-500/50 shadow-[0_0_16px_rgba(139,92,246,0.25)]'
                                : 'ring-1 ring-white/10 text-zinc-400 hover:bg-white/10 hover:text-white'
                        }`}
                    >
                        {audioEnabled ? <Volume2 size={19} /> : <VolumeX size={19} />}
                    </button>
                </div>
            </header>

            {/* Main Split Workspace */}
            <div className="flex-1 flex flex-col lg:flex-row h-full w-full overflow-hidden relative">
                {/* Ambient Atmospheric Glow */}
                <div
                    className={`absolute top-1/2 left-1/3 w-[75vw] h-[75vw] -translate-y-1/2 -translate-x-1/2 rounded-full blur-[180px] opacity-[0.14] pointer-events-none transition-colors duration-[2000ms] ${
                        currentDanger >= 70
                            ? 'bg-red-600'
                            : isInside
                            ? 'bg-rose-600'
                            : 'bg-cyan-600'
                    }`}
                />

                {/* ============================================================
                    LEFT PANE: CINEMATIC VIEWPORT & BIOMETRIC HUD
                   ============================================================ */}
                <div
                    className={`${
                        isFullViewport
                            ? 'w-full h-full fixed inset-0 z-50 p-0 bg-black'
                            : 'w-full lg:w-[57%] h-[44vh] lg:h-full p-3 lg:p-4'
                    } relative flex flex-col transition-all duration-500 z-10`}
                >
                    <div className="flex-1 relative rounded-[2rem] overflow-hidden bg-[#030306] flex items-center justify-center group isolate ring-1 ring-white/15 shadow-[0_24px_80px_rgba(0,0,0,0.95)]">
                        {/* Holographic Corner Reticles */}
                        <div className="absolute top-3 left-3 w-5 h-5 border-t-2 border-l-2 border-white/25 rounded-tl-lg pointer-events-none z-20" />
                        <div className="absolute top-3 right-3 w-5 h-5 border-t-2 border-r-2 border-white/25 rounded-tr-lg pointer-events-none z-20" />
                        <div className="absolute bottom-3 left-3 w-5 h-5 border-b-2 border-l-2 border-white/25 rounded-bl-lg pointer-events-none z-20" />
                        <div className="absolute bottom-3 right-3 w-5 h-5 border-b-2 border-r-2 border-white/25 rounded-br-lg pointer-events-none z-20" />

                        {/* Threat Pulse Vignette */}
                        {currentDanger > 0 && (
                            <div
                                className={`absolute inset-0 pointer-events-none z-10 transition-all duration-1000 ${
                                    currentDanger >= 75 ? 'animate-pulse' : ''
                                }`}
                                style={{
                                    boxShadow: `inset 0 0 ${currentDanger * 2.8 + 50}px rgba(225,29,72,${Math.min(
                                        currentDanger / 100 + 0.12,
                                        0.92
                                    )})`,
                                    opacity: currentDanger / 100
                                }}
                            />
                        )}

                        {/* Active Rendered Image */}
                        {currentDisplayImage ? (
                            <>
                                <img
                                    src={currentDisplayImage}
                                    className="absolute inset-0 w-full h-full object-cover opacity-25 blur-[45px] scale-125 saturate-150 -z-10"
                                    alt=""
                                />
                                <div className="absolute inset-0 bg-gradient-to-t from-black/85 via-transparent to-black/45 -z-10" />

                                <div className="relative w-full h-full flex items-center justify-center overflow-hidden">
                                    <img
                                        src={currentDisplayImage}
                                        className={`w-full h-full object-cover transition-all duration-[1400ms] ease-out ${
                                            !isImageRevealed && isInside
                                                ? 'blur-[45px] scale-110 opacity-30'
                                                : 'blur-0 scale-100 opacity-100 animate-slow-breathe'
                                        }`}
                                        alt="Character Scene"
                                    />
                                </div>

                                <div className="absolute inset-0 pointer-events-none scanlines opacity-15 z-10" />

                                {isDigested && (
                                    <div className="absolute top-0 left-0 w-full p-3.5 bg-red-950/95 backdrop-blur-3xl z-40 border-b border-red-500/70 flex items-center justify-center gap-3 shadow-2xl">
                                        <Skull className="w-5 h-5 text-red-400 animate-bounce" />
                                        <span className="font-black text-red-100 tracking-[0.22em] uppercase text-xs">
                                            CRITICAL: Complete Assimilation / Digestion Reached
                                        </span>
                                    </div>
                                )}

                                {!isImageRevealed && isInside && !isDigested && (
                                    <div className="absolute inset-0 flex flex-col items-center justify-center bg-black/75 backdrop-blur-xl z-20 p-4">
                                        <div className="flex flex-col items-center gap-3.5 p-7 bg-[#0b0407]/95 rounded-3xl ring-1 ring-rose-500/50 text-center max-w-sm shadow-[0_0_60px_rgba(244,63,94,0.3)]">
                                            <ShieldAlert className="w-12 h-12 text-rose-400 animate-pulse" />
                                            <h3 className="text-zinc-50 font-black tracking-widest uppercase text-xs">
                                                Sensory Optical Shield Active
                                            </h3>
                                            <p className="text-zinc-300 text-xs leading-relaxed">
                                                Internal anatomical imagery is obscured while the safety filter is engaged.
                                            </p>
                                            <button
                                                onClick={() => setIsImageRevealed(true)}
                                                className="mt-1 px-5 py-2.5 bg-rose-600/40 hover:bg-rose-600 text-rose-50 rounded-xl text-xs font-bold uppercase tracking-widest transition-all ring-1 ring-rose-400 flex items-center gap-2"
                                            >
                                                <Eye size={15} /> Reveal Internal Visual
                                            </button>
                                        </div>
                                    </div>
                                )}
                            </>
                        ) : (
                            <div className="absolute inset-0 flex flex-col items-center justify-center text-white/15 bg-[#030307]">
                                {isGenerating ? (
                                    <div className="flex flex-col items-center gap-5 px-4">
                                        <div className="relative flex items-center justify-center">
                                            <div
                                                className={`absolute w-32 h-32 border border-${themeColor}-500/25 rounded-full animate-ping`}
                                            />
                                            <div
                                                className={`absolute w-24 h-24 border-t-2 border-b-2 border-${themeColor}-400/60 rounded-full animate-spin`}
                                            />
                                            <Loader2
                                                className={`w-9 h-9 animate-spin text-${themeColor}-300`}
                                            />
                                        </div>
                                        <PipelineMonitor stage={pipelineStage} mode={pipelineMode} />
                                    </div>
                                ) : (
                                    <div className="flex flex-col items-center opacity-45">
                                        <Scan className="w-20 h-20 mb-3 stroke-1 text-violet-400" />
                                        <span className="font-mono text-xs tracking-[0.25em] uppercase font-bold text-zinc-400">
                                            Awaiting Character Creation
                                        </span>
                                    </div>
                                )}
                            </div>
                        )}

                        {/* BIOMETRIC & TACTICAL GLASS HUD OVERLAY */}
                        {activeCharId && !isCreating && currentNode && (
                            <div className="absolute inset-0 pointer-events-none p-4 lg:p-5 flex flex-col justify-between z-30">
                                {/* Top Row: Organ Telemetry, Character-Driven Event Triggers & Camera Controls */}
                                <div
                                    className="flex justify-between items-start w-full transition-opacity duration-300"
                                    style={{ opacity: showHUD ? 1 : 0 }}
                                >
                                    <div className="flex flex-col gap-2.5 max-w-[295px]">
                                        {/* Location & Organ Type Pill */}
                                        <div className="flex flex-col gap-1.5 px-3.5 py-2.5 rounded-2xl backdrop-blur-3xl ring-1 ring-white/15 bg-black/75 shadow-2xl pointer-events-auto">
                                            <div className="flex items-center justify-between gap-2 font-bold text-xs uppercase tracking-wider">
                                                <div className="flex items-center gap-2 truncate">
                                                    <MapPin
                                                        size={15}
                                                        className={
                                                            isInside
                                                                ? 'text-rose-400 animate-pulse flex-shrink-0'
                                                                : 'text-cyan-400 flex-shrink-0'
                                                        }
                                                    />
                                                    <span className="text-zinc-50 truncate">
                                                        {currentNode.name}
                                                    </span>
                                                </div>
                                                <span
                                                    className={`text-[9px] px-2 py-0.5 rounded-full font-extrabold flex-shrink-0 ${
                                                        isInside
                                                            ? 'bg-rose-950/90 text-rose-300 ring-1 ring-rose-500/40'
                                                            : 'bg-cyan-950/90 text-cyan-300 ring-1 ring-cyan-500/40'
                                                    }`}
                                                >
                                                    {isInside ? 'INSIDE' : 'OUTSIDE'}
                                                </span>
                                            </div>
                                            <div className="flex items-center justify-between text-[10px] font-mono text-zinc-400 border-t border-white/10 pt-1">
                                                <span>{currentNode.organType || 'Chamber'}</span>
                                                <span className="flex items-center gap-1 text-amber-300/90">
                                                    <Thermometer size={10} />
                                                    {currentNode.temperature || '37.5°C'}
                                                </span>
                                            </div>
                                        </div>

                                        {/* Character-Driven Transition Buttons (Slip / Swallow / Release) */}
                                        <div className="flex gap-1.5 pointer-events-auto">
                                            {deeperNode && (
                                                <button
                                                    onClick={() =>
                                                        handleChat(null, null, deeperNode.id)
                                                    }
                                                    disabled={isGenerating}
                                                    title={`Trigger scene event where ${activeChar?.name} accidentally or intentionally moves you to ${deeperNode.name}`}
                                                    className="flex-1 px-3 py-2 rounded-xl bg-rose-600/35 hover:bg-rose-600/60 backdrop-blur-3xl ring-1 ring-rose-400/50 text-rose-100 text-[10px] font-black uppercase tracking-wider flex items-center justify-center gap-1.5 shadow-lg transition-all disabled:opacity-40"
                                                >
                                                    <ArrowDown size={13} />
                                                    <span>To {deeperNode.name}</span>
                                                </button>
                                            )}
                                            {shallowerNode && (
                                                <button
                                                    onClick={() =>
                                                        handleChat(null, null, shallowerNode.id)
                                                    }
                                                    disabled={isGenerating}
                                                    title={`Trigger scene event toward ${shallowerNode.name}`}
                                                    className="px-3 py-2 rounded-xl bg-cyan-600/30 hover:bg-cyan-600/55 backdrop-blur-3xl ring-1 ring-cyan-400/50 text-cyan-100 text-[10px] font-black uppercase tracking-wider flex items-center justify-center gap-1 shadow-lg transition-all disabled:opacity-40"
                                                >
                                                    <ArrowUp size={13} />
                                                    <span>To {shallowerNode.name}</span>
                                                </button>
                                            )}
                                        </div>

                                        {/* Depth & Risk Bars when Inside */}
                                        {isInside && (
                                            <div className="bg-black/75 backdrop-blur-3xl rounded-2xl ring-1 ring-white/15 p-3.5 flex flex-col gap-3 pointer-events-auto shadow-2xl">
                                                <div>
                                                    <div className="flex justify-between items-center text-[10px] font-extrabold uppercase tracking-widest mb-1.5">
                                                        <span className="text-zinc-400 flex items-center gap-1.5">
                                                            <ArrowDownToLine size={12} /> Tract Depth
                                                        </span>
                                                        <span className="font-mono text-rose-300">
                                                            {depthPercentage}%
                                                        </span>
                                                    </div>
                                                    <div className="w-full h-1.5 bg-black/90 rounded-full overflow-hidden ring-1 ring-white/10">
                                                        <div
                                                            className="h-full bg-gradient-to-r from-violet-500 to-rose-500 transition-all duration-700"
                                                            style={{
                                                                width: `${Math.max(4, depthPercentage)}%`
                                                            }}
                                                        />
                                                    </div>
                                                </div>

                                                <div>
                                                    <div className="flex justify-between items-center text-[10px] font-extrabold uppercase tracking-widest mb-1.5">
                                                        <span
                                                            className={`flex items-center gap-1.5 ${
                                                                currentDanger >= 75
                                                                    ? 'text-red-400 animate-pulse'
                                                                    : 'text-zinc-400'
                                                            }`}
                                                        >
                                                            <Flame size={12} /> Risk Level
                                                        </span>
                                                        <span
                                                            className={`font-mono ${
                                                                currentDanger >= 75
                                                                    ? 'text-red-400'
                                                                    : 'text-orange-300'
                                                            }`}
                                                        >
                                                            {currentDanger}%
                                                        </span>
                                                    </div>
                                                    <div className="w-full h-1.5 bg-black/90 rounded-full overflow-hidden ring-1 ring-white/10">
                                                        <div
                                                            className={`h-full transition-all duration-700 ${
                                                                currentDanger >= 75
                                                                    ? 'bg-red-500 shadow-[0_0_12px_rgba(239,68,68,0.9)]'
                                                                    : 'bg-gradient-to-r from-amber-500 to-orange-500'
                                                            }`}
                                                            style={{
                                                                width: `${Math.max(4, currentDanger)}%`
                                                            }}
                                                        />
                                                    </div>
                                                    <div
                                                        className="text-[10px] text-zinc-300 truncate mt-1.5 pt-1.5 border-t border-white/10"
                                                        title={currentEnv}
                                                    >
                                                        {currentEnv}
                                                    </div>
                                                </div>
                                            </div>
                                        )}
                                    </div>

                                    {/* Top Right Camera & HUD Buttons */}
                                    <div className="flex flex-col items-end gap-2.5 pointer-events-auto">
                                        <div className="flex items-center gap-1.5">
                                            <button
                                                onClick={handleDownloadImage}
                                                disabled={!currentDisplayImage}
                                                title="Save Current Frame"
                                                className="p-2.5 rounded-xl bg-black/75 backdrop-blur-3xl ring-1 ring-white/15 text-zinc-300 hover:text-white hover:bg-white/10 transition-all shadow-xl disabled:opacity-30"
                                            >
                                                <Download size={16} />
                                            </button>
                                            <button
                                                onClick={handleRerenderViewport}
                                                disabled={isRerenderingVisual || isGenerating}
                                                title="Re-shoot Current Frame with 3-AI Style Critic"
                                                className="p-2.5 rounded-xl bg-black/75 backdrop-blur-3xl ring-1 ring-white/15 text-zinc-300 hover:text-white hover:bg-white/10 transition-all shadow-xl disabled:opacity-40"
                                            >
                                                <RefreshCw
                                                    size={16}
                                                    className={
                                                        isRerenderingVisual
                                                            ? 'animate-spin text-violet-400'
                                                            : ''
                                                    }
                                                />
                                            </button>
                                            <button
                                                onClick={() => setIsFullViewport(!isFullViewport)}
                                                title="Toggle Fullscreen Viewport"
                                                className="p-2.5 rounded-xl bg-black/75 backdrop-blur-3xl ring-1 ring-white/15 text-zinc-300 hover:text-white hover:bg-white/10 transition-all shadow-xl"
                                            >
                                                {isFullViewport ? (
                                                    <Minimize2 size={16} />
                                                ) : (
                                                    <Maximize2 size={16} />
                                                )}
                                            </button>
                                            <button
                                                onClick={() => setShowHUD(!showHUD)}
                                                title="Toggle HUD Overlay"
                                                className="p-2.5 rounded-xl bg-black/75 backdrop-blur-3xl ring-1 ring-white/15 text-zinc-300 hover:text-white hover:bg-white/10 transition-all shadow-xl"
                                            >
                                                {showHUD ? <EyeOff size={16} /> : <Eye size={16} />}
                                            </button>
                                        </div>

                                        {isInside && (
                                            <div className="flex flex-col bg-black/80 backdrop-blur-3xl p-1 rounded-2xl ring-1 ring-white/15 shadow-xl gap-1">
                                                <button
                                                    onClick={() => setViewPerspective('external')}
                                                    className={`px-3.5 py-2 rounded-xl text-[10px] font-black uppercase tracking-widest flex items-center gap-2 transition-all ${
                                                        viewPerspective === 'external'
                                                            ? 'bg-cyan-500/30 text-cyan-200 ring-1 ring-cyan-400/50 shadow-[0_0_15px_rgba(34,211,238,0.3)]'
                                                            : 'text-zinc-400 hover:text-white'
                                                    }`}
                                                >
                                                    <MonitorPlay size={14} /> Exterior Cam
                                                </button>
                                                <button
                                                    onClick={() => setViewPerspective('internal')}
                                                    className={`px-3.5 py-2 rounded-xl text-[10px] font-black uppercase tracking-widest flex items-center gap-2 transition-all ${
                                                        viewPerspective === 'internal'
                                                            ? 'bg-rose-500/30 text-rose-200 ring-1 ring-rose-400/50 shadow-[0_0_15px_rgba(244,63,94,0.3)]'
                                                            : 'text-zinc-400 hover:text-white'
                                                    }`}
                                                >
                                                    <Layers size={14} /> Inside Cam
                                                </button>
                                            </div>
                                        )}
                                    </div>
                                </div>

                                {/* Bottom Row: Status & Connected Anatomical Pathways */}
                                <div
                                    className="hidden sm:flex justify-between items-end w-full gap-3 transition-opacity duration-300"
                                    style={{ opacity: showHUD ? 1 : 0 }}
                                >
                                    <div className="bg-black/80 backdrop-blur-3xl rounded-2xl ring-1 ring-white/15 p-3.5 pointer-events-auto w-[255px] shadow-2xl">
                                        <div className="flex items-center justify-between mb-2 pb-1.5 border-b border-white/10">
                                            <span className="text-[10px] font-black uppercase tracking-widest text-violet-300 flex items-center gap-1.5">
                                                <BrainCircuit size={14} /> Status & Bond
                                            </span>
                                            <button
                                                onClick={() => setRightTab('codex')}
                                                className="text-[9px] font-mono uppercase text-zinc-400 hover:text-white underline"
                                            >
                                                Codex
                                            </button>
                                        </div>
                                        <div className="space-y-2 text-xs">
                                            <div className="flex justify-between items-center bg-white/[0.04] px-2.5 py-1.5 rounded-lg">
                                                <span className="text-zinc-400 text-[10px] uppercase font-bold">
                                                    Condition
                                                </span>
                                                <span className="text-zinc-100 font-bold text-[11px] truncate max-w-[135px]">
                                                    {memoryState.physicalCondition || 'Steady'}
                                                </span>
                                            </div>
                                            <div className="bg-white/[0.04] px-2.5 py-2 rounded-lg">
                                                <div className="flex justify-between items-center mb-1">
                                                    <span className="text-zinc-400 text-[10px] uppercase font-bold">
                                                        Trust Bond
                                                    </span>
                                                    <span
                                                        className={`font-mono font-bold text-[11px] ${
                                                            trustScore > 20
                                                                ? 'text-emerald-300'
                                                                : trustScore < -20
                                                                ? 'text-rose-400'
                                                                : 'text-zinc-300'
                                                        }`}
                                                    >
                                                        {trustScore > 0 ? `+${trustScore}` : trustScore}
                                                    </span>
                                                </div>
                                                <div className="w-full h-1.5 bg-black/90 rounded-full overflow-hidden">
                                                    <div
                                                        className={`h-full transition-all duration-700 ${
                                                            trustScore > 20
                                                                ? 'bg-emerald-500'
                                                                : trustScore < -20
                                                                ? 'bg-rose-500'
                                                                : 'bg-violet-400'
                                                        }`}
                                                        style={{
                                                            width: `${Math.max(
                                                                4,
                                                                (trustScore + 100) / 2
                                                            )}%`
                                                        }}
                                                    />
                                                </div>
                                            </div>
                                        </div>
                                    </div>

                                    <div className="bg-black/80 backdrop-blur-3xl rounded-2xl ring-1 ring-white/15 p-3.5 pointer-events-auto w-[255px] shadow-2xl">
                                        <div className="flex items-center justify-between mb-2 pb-1.5 border-b border-white/10">
                                            <span
                                                className={`text-[10px] font-black uppercase tracking-widest flex items-center gap-1.5 ${
                                                    isInside ? 'text-rose-300' : 'text-cyan-300'
                                                }`}
                                            >
                                                <Network size={14} /> Anatomy Pathways
                                            </span>
                                            <button
                                                onClick={() => setRightTab('anatomy')}
                                                className="text-[9px] font-mono uppercase text-zinc-400 hover:text-white underline"
                                            >
                                                Body Map
                                            </button>
                                        </div>
                                        <div className="flex flex-col gap-1.5 max-h-28 overflow-y-auto custom-scrollbar">
                                            {connectedNodes.length > 0 ? (
                                                connectedNodes.map((n) => (
                                                    <button
                                                        key={n.id}
                                                        onClick={() => handleChat(null, null, n.id)}
                                                        disabled={isGenerating}
                                                        className="text-[11px] font-bold text-zinc-100 flex items-center justify-between px-3 py-2 rounded-xl bg-white/[0.04] hover:bg-violet-600/35 ring-1 ring-white/10 hover:ring-violet-400/50 transition-all group text-left disabled:opacity-40"
                                                    >
                                                        <div className="flex items-center gap-2 truncate">
                                                            <span
                                                                className={`w-2 h-2 rounded-full flex-shrink-0 ${
                                                                    n.isOutside
                                                                        ? 'bg-cyan-400 shadow-[0_0_8px_rgba(34,211,238,1)]'
                                                                        : 'bg-rose-400 shadow-[0_0_8px_rgba(244,63,94,1)]'
                                                                }`}
                                                            />
                                                            <span className="truncate">
                                                                To {n.name}
                                                            </span>
                                                        </div>
                                                        <ChevronRight
                                                            size={14}
                                                            className="text-zinc-500 group-hover:translate-x-0.5 group-hover:text-violet-300 flex-shrink-0"
                                                        />
                                                    </button>
                                                ))
                                            ) : (
                                                <div className="text-[10px] text-zinc-500 uppercase font-bold py-2 text-center">
                                                    No Connected Paths
                                                </div>
                                            )}
                                        </div>
                                    </div>
                                </div>
                            </div>
                        )}

                        {isGenerating && activeCharId && !isCreating && (
                            <div className="absolute bottom-5 left-1/2 -translate-x-1/2 z-40">
                                <PipelineMonitor stage={pipelineStage} mode="turn" />
                            </div>
                        )}
                    </div>
                </div>

                {/* ============================================================
                    RIGHT PANE: GENESIS STUDIO OR MULTI-TAB NEURAL TERMINAL
                   ============================================================ */}
                <div className="w-full lg:w-[43%] flex flex-col overflow-hidden p-3 lg:p-4 lg:pl-0 z-10">
                    {isCreating ? (
                        <div className="flex flex-col h-full w-full overflow-y-auto custom-scrollbar">
                            <form
                                onSubmit={generateCharacter}
                                className="w-full max-w-xl m-auto p-6 sm:p-7 bg-[#06060c]/95 backdrop-blur-3xl rounded-[2.2rem] ring-1 ring-white/15 shadow-2xl flex flex-col gap-4 justify-center relative"
                            >
                                <div className="space-y-1.5">
                                    <div className="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-500/15 ring-1 ring-cyan-400/40 text-cyan-300 text-[10px] font-mono uppercase tracking-widest">
                                        <Fingerprint size={13} /> Comparative Biology & Style Studio
                                    </div>
                                    <h2 className="text-2xl sm:text-3xl font-black tracking-tight text-white">
                                        Create Character
                                    </h2>
                                    <p className="text-zinc-400 text-xs leading-relaxed">
                                        Synthesizes a species-accurate anatomical body map (e.g., Mouth → Throat → Stomach → Intestines), realistic dialogue voice, and art-style-locked visuals verified by a 3-AI image studio.
                                    </p>
                                </div>

                                <div>
                                    <span className="text-[10px] font-extrabold uppercase tracking-widest text-zinc-400 mb-1.5 block">
                                        Quick Character Blueprints
                                    </span>
                                    <div className="flex flex-wrap gap-1.5">
                                        {PRESET_ARCHETYPES.map((preset, idx) => (
                                            <button
                                                type="button"
                                                key={idx}
                                                onClick={() => {
                                                    setNewCharConcept(preset.prompt);
                                                    setNewCharStyle(preset.style);
                                                }}
                                                className="px-2.5 py-1.5 bg-white/[0.04] hover:bg-violet-600/25 ring-1 ring-white/10 hover:ring-violet-400/50 rounded-xl text-[11px] font-bold text-zinc-200 transition-all flex items-center gap-1.5"
                                            >
                                                <span className="text-[9px] font-mono text-violet-400">
                                                    {preset.tag}
                                                </span>
                                                <span>{preset.name}</span>
                                            </button>
                                        ))}
                                    </div>
                                </div>

                                {errorMsg && (
                                    <div className="bg-rose-950/85 ring-1 ring-rose-500/60 text-rose-100 p-3 rounded-2xl text-xs font-bold flex items-center gap-2.5">
                                        <AlertCircle className="w-4 h-4 flex-shrink-0 text-rose-400" />
                                        <span>{errorMsg}</span>
                                    </div>
                                )}

                                <div className="space-y-3.5">
                                    <div>
                                        <label className="text-[10px] font-extrabold uppercase tracking-widest text-zinc-400 mb-1 block">
                                            Character Concept, Species, or Canon Name
                                        </label>
                                        <textarea
                                            required
                                            value={newCharConcept}
                                            onChange={(e) => setNewCharConcept(e.target.value)}
                                            placeholder="e.g., A warm-hearted giantess in a sunlit forest, an elder red dragon, a colossal wolf, or Bowser..."
                                            className="w-full h-20 bg-black/70 rounded-2xl p-3 text-zinc-100 ring-1 ring-white/15 focus:ring-2 focus:ring-violet-500 outline-none resize-none transition-all placeholder:text-zinc-600 text-xs leading-relaxed"
                                        />
                                    </div>

                                    {/* Visual Art Style Selector Chips + Custom Prompt */}
                                    <div>
                                        <div className="flex items-center justify-between mb-1.5">
                                            <label className="text-[10px] font-extrabold uppercase tracking-widest text-zinc-400 flex items-center gap-1.5">
                                                <Palette size={12} className="text-violet-400" />{' '}
                                                Visual Art Style Lock
                                            </label>
                                        </div>
                                        <div className="flex flex-wrap gap-1.5 mb-2">
                                            {VISUAL_STYLE_PRESETS.map((st, idx) => {
                                                const isActive = newCharStyle === st.prompt;
                                                return (
                                                    <button
                                                        type="button"
                                                        key={idx}
                                                        onClick={() => setNewCharStyle(st.prompt)}
                                                        className={`px-2.5 py-1 rounded-lg text-[10px] font-bold transition-all ${
                                                            isActive
                                                                ? 'bg-violet-500/35 text-violet-100 ring-1 ring-violet-400'
                                                                : 'bg-white/[0.04] text-zinc-400 hover:text-white ring-1 ring-white/10'
                                                        }`}
                                                    >
                                                        {st.label}
                                                    </button>
                                                );
                                            })}
                                        </div>
                                        <input
                                            required
                                            value={newCharStyle}
                                            onChange={(e) => setNewCharStyle(e.target.value)}
                                            className="w-full bg-black/70 rounded-xl px-3 py-2.5 text-zinc-100 ring-1 ring-white/15 focus:ring-2 focus:ring-violet-500 outline-none transition-all text-[11px]"
                                        />
                                    </div>

                                    <div>
                                        <div className="flex items-center justify-between mb-1">
                                            <label className="text-[10px] font-extrabold uppercase tracking-widest text-zinc-400">
                                                Reference Image (Optional)
                                            </label>
                                            {referenceImage && (
                                                <button
                                                    type="button"
                                                    onClick={() => setReferenceImage(null)}
                                                    className="text-rose-400 text-[10px] font-bold uppercase"
                                                >
                                                    Clear
                                                </button>
                                            )}
                                        </div>
                                        <div
                                            onClick={() => fileInputRef.current?.click()}
                                            className={`w-full h-16 rounded-2xl border-2 transition-all cursor-pointer flex items-center justify-center overflow-hidden relative group ${
                                                referenceImage
                                                    ? 'border-violet-400/50 bg-black'
                                                    : 'border-dashed border-white/15 bg-black/50 hover:bg-black/70'
                                            }`}
                                        >
                                            <input
                                                type="file"
                                                accept="image/*"
                                                ref={fileInputRef}
                                                onChange={handleImageUpload}
                                                className="hidden"
                                            />
                                            {referenceImage ? (
                                                <img
                                                    src={referenceImage}
                                                    alt="Reference"
                                                    className="w-full h-full object-cover"
                                                />
                                            ) : (
                                                <div className="flex items-center gap-2 text-zinc-500 group-hover:text-zinc-300">
                                                    <Upload size={16} />
                                                    <span className="text-[10px] font-extrabold uppercase tracking-wider">
                                                        Attach Character Reference Image
                                                    </span>
                                                </div>
                                            )}
                                        </div>
                                    </div>
                                </div>

                                {isGenerating && (
                                    <PipelineMonitor stage={pipelineStage} mode="genesis" />
                                )}

                                <button
                                    disabled={isGenerating || !newCharConcept.trim()}
                                    className="w-full py-3.5 bg-gradient-to-r from-violet-500 via-fuchsia-500 to-cyan-500 text-white rounded-2xl font-black text-xs tracking-[0.2em] uppercase hover:brightness-110 disabled:opacity-40 transition-all flex items-center justify-center gap-2.5 shadow-[0_0_30px_rgba(139,92,246,0.45)]"
                                >
                                    {isGenerating ? (
                                        <Loader2 className="w-4 h-4 animate-spin" />
                                    ) : (
                                        <Sparkles className="w-4 h-4" />
                                    )}
                                    {isGenerating
                                        ? 'Synthesizing Character...'
                                        : 'Initialize Character'}
                                </button>
                            </form>
                        </div>
                    ) : (
                        <div className="flex flex-col h-full bg-[#06060c]/95 backdrop-blur-3xl rounded-[2.2rem] ring-1 ring-white/15 overflow-hidden relative shadow-2xl">
                            {/* Top Terminal Header + Mode Tabs */}
                            <div className="px-5 py-3.5 border-b border-white/10 bg-black/80 flex flex-wrap items-center justify-between gap-2 z-20">
                                <div className="flex items-center gap-3 min-w-0">
                                    <div
                                        className={`w-11 h-11 rounded-2xl overflow-hidden flex-shrink-0 relative ring-2 transition-all ${
                                            isPlayingAudio
                                                ? 'ring-violet-400 scale-105 shadow-[0_0_20px_rgba(139,92,246,0.7)]'
                                                : 'ring-white/15'
                                        }`}
                                    >
                                        {activeChar?.avatar ? (
                                            <img
                                                src={activeChar.avatar}
                                                alt=""
                                                className="w-full h-full object-cover"
                                            />
                                        ) : (
                                            <div className="w-full h-full bg-violet-950 flex items-center justify-center font-black">
                                                {activeChar?.name?.[0]}
                                            </div>
                                        )}
                                    </div>
                                    <div className="min-w-0">
                                        <div className="flex items-center gap-2">
                                            <h3 className="font-black text-base sm:text-lg tracking-tight text-white truncate">
                                                {activeChar?.name}
                                            </h3>
                                            {isPlayingAudio && (
                                                <div className="flex items-end gap-0.5 h-3.5">
                                                    <span className="w-0.5 h-2 bg-violet-400 animate-bounce" />
                                                    <span className="w-0.5 h-3.5 bg-fuchsia-400 animate-pulse" />
                                                    <span className="w-0.5 h-2.5 bg-cyan-400 animate-bounce" />
                                                </div>
                                            )}
                                        </div>
                                        <div className="flex items-center gap-2">
                                            <span
                                                className={`w-2 h-2 rounded-full ${
                                                    isInside
                                                        ? 'bg-rose-500 animate-pulse'
                                                        : 'bg-cyan-400'
                                                }`}
                                            />
                                            <span className="text-[10px] font-mono uppercase tracking-wider text-zinc-400 truncate">
                                                {activeChar?.archetypeTag || 'CHARACTER'} •{' '}
                                                {currentNode.name}
                                            </span>
                                        </div>
                                    </div>
                                </div>

                                <div className="flex items-center gap-1 bg-white/[0.04] p-1 rounded-xl ring-1 ring-white/10">
                                    <button
                                        onClick={() => setRightTab('stream')}
                                        className={`px-2.5 py-1.5 rounded-lg text-[10px] font-extrabold uppercase tracking-wider flex items-center gap-1.5 transition-all ${
                                            rightTab === 'stream'
                                                ? 'bg-violet-500/30 text-violet-200 ring-1 ring-violet-400/50'
                                                : 'text-zinc-400 hover:text-white'
                                        }`}
                                    >
                                        <MessageSquare size={12} /> Feed
                                    </button>
                                    <button
                                        onClick={() => setRightTab('anatomy')}
                                        className={`px-2.5 py-1.5 rounded-lg text-[10px] font-extrabold uppercase tracking-wider flex items-center gap-1.5 transition-all ${
                                            rightTab === 'anatomy'
                                                ? 'bg-rose-500/30 text-rose-200 ring-1 ring-rose-400/50'
                                                : 'text-zinc-400 hover:text-white'
                                        }`}
                                    >
                                        <Network size={12} /> Body Map
                                    </button>
                                    <button
                                        onClick={() => setRightTab('codex')}
                                        className={`px-2.5 py-1.5 rounded-lg text-[10px] font-extrabold uppercase tracking-wider flex items-center gap-1.5 transition-all ${
                                            rightTab === 'codex'
                                                ? 'bg-cyan-500/30 text-cyan-200 ring-1 ring-cyan-400/50'
                                                : 'text-zinc-400 hover:text-white'
                                        }`}
                                    >
                                        <BookOpen size={12} /> Codex
                                    </button>
                                </div>
                            </div>

                            {/* ================================================
                                TAB 1: CONVERSATION & ROLEPLAY STREAM
                               ================================================ */}
                            {rightTab === 'stream' && (
                                <div className="flex-1 overflow-y-auto p-4 sm:p-5 space-y-5 scroll-smooth custom-scrollbar relative">
                                    {errorMsg && (
                                        <div className="bg-rose-950/85 ring-1 ring-rose-500/60 text-rose-100 p-3.5 rounded-2xl text-xs font-bold flex items-center justify-center gap-2.5">
                                            <AlertCircle className="w-4 h-4 text-rose-400 flex-shrink-0" />
                                            <span>{errorMsg}</span>
                                        </div>
                                    )}

                                    {chatLogs[activeCharId]?.map((log, i) =>
                                        log.role === 'event' ? (
                                            <div
                                                key={i}
                                                className="flex items-center justify-center my-1"
                                            >
                                                <span className="px-3.5 py-1 rounded-full bg-violet-950/60 border border-violet-500/30 text-[10px] font-mono uppercase tracking-wider text-violet-300">
                                                    {log.text}
                                                </span>
                                            </div>
                                        ) : (
                                            <div
                                                key={i}
                                                className={`flex flex-col w-full ${
                                                    log.role === 'user' ? 'items-end' : 'items-start'
                                                }`}
                                            >
                                                <div
                                                    className={`p-4 sm:p-5 rounded-3xl max-w-[94%] relative text-xs leading-relaxed shadow-xl transition-all ${
                                                        log.role === 'user'
                                                            ? log.location !== 'Outside'
                                                                ? 'bg-gradient-to-br from-rose-950/85 to-[#0b0408] text-rose-50 ring-1 ring-rose-500/35 rounded-br-sm'
                                                                : 'bg-gradient-to-br from-cyan-950/85 to-[#040a0e] text-cyan-50 ring-1 ring-cyan-500/35 rounded-br-sm'
                                                            : 'bg-[#090912]/95 ring-1 ring-white/10 text-zinc-100 rounded-bl-sm'
                                                    }`}
                                                >
                                                    {/* Message Header */}
                                                    <div className="text-[10px] font-black uppercase tracking-widest mb-2.5 flex items-center justify-between gap-2 text-zinc-500">
                                                        <div className="flex items-center gap-2 flex-wrap">
                                                            <span
                                                                className={
                                                                    log.role === 'user'
                                                                        ? log.location !== 'Outside'
                                                                            ? 'text-rose-400'
                                                                            : 'text-cyan-400'
                                                                        : 'text-violet-400'
                                                                }
                                                            >
                                                                {log.role === 'user'
                                                                    ? 'You'
                                                                    : activeChar?.name}
                                                            </span>
                                                            {log.location && (
                                                                <span className="flex items-center gap-1 bg-black/75 px-2.5 py-0.5 rounded-md ring-1 ring-white/10 text-zinc-300">
                                                                    <MapPin
                                                                        size={10}
                                                                        className="text-violet-400"
                                                                    />
                                                                    {log.location}
                                                                </span>
                                                            )}
                                                            {log.role === 'model' &&
                                                                log.transitionOutcome &&
                                                                log.transitionOutcome !== 'stayed' && (
                                                                    <span
                                                                        className={`px-2 py-0.5 rounded-md text-[9px] font-extrabold uppercase ${
                                                                            log.transitionOutcome ===
                                                                            'accidental'
                                                                                ? 'bg-amber-950/90 text-amber-300 ring-1 ring-amber-500/40'
                                                                                : log.transitionOutcome ===
                                                                                  'failed_attempt'
                                                                                ? 'bg-zinc-800 text-zinc-300 ring-1 ring-white/15'
                                                                                : 'bg-rose-950/90 text-rose-300 ring-1 ring-rose-500/40'
                                                                        }`}
                                                                    >
                                                                        {log.transitionOutcome ===
                                                                        'accidental'
                                                                            ? 'Accidental Slip'
                                                                            : log.transitionOutcome ===
                                                                              'failed_attempt'
                                                                            ? 'Attempt Stalled'
                                                                            : 'Character Action'}
                                                                    </span>
                                                                )}
                                                        </div>

                                                        {log.role === 'model' && log.spokenText && (
                                                            <button
                                                                onClick={() =>
                                                                    playTTS(
                                                                        log.spokenText,
                                                                        activeChar?.voice,
                                                                        log.vocalEmotion
                                                                    )
                                                                }
                                                                title="Replay Voice Audio"
                                                                className="p-1.5 rounded-lg bg-white/5 hover:bg-violet-500/30 text-zinc-400 hover:text-violet-200 transition-colors"
                                                            >
                                                                <Play size={11} />
                                                            </button>
                                                        )}
                                                    </div>

                                                    {/* Physical Sensation & Character Action */}
                                                    {log.role === 'model' && (
                                                        <div className="space-y-2.5 mb-3">
                                                            {log.visceralSensation &&
                                                                (!log.isConversationalTurn ||
                                                                    log.location !== 'Outside') && (
                                                                    <div className="flex items-start gap-2.5 bg-black/65 rounded-xl p-3 ring-1 ring-rose-500/25">
                                                                        <HeartPulse
                                                                            size={15}
                                                                            className="text-rose-400 mt-0.5 flex-shrink-0 animate-pulse"
                                                                        />
                                                                        <p className="text-[11px] text-rose-200/95 italic leading-relaxed">
                                                                            <span className="font-extrabold text-[9px] uppercase tracking-widest text-rose-400 block mb-0.5">
                                                                                Biological & Scene Sensation
                                                                            </span>
                                                                            {log.visceralSensation}
                                                                        </p>
                                                                    </div>
                                                                )}

                                                            {log.actionText && (
                                                                <div className="bg-black/55 rounded-xl p-3 ring-1 ring-white/5">
                                                                    <p className="text-xs text-zinc-300 leading-relaxed">
                                                                        {renderFormattedText(
                                                                            log.actionText
                                                                        )}
                                                                    </p>
                                                                </div>
                                                            )}
                                                        </div>
                                                    )}

                                                    {/* Spoken Dialogue */}
                                                    <p className="font-semibold text-zinc-50 text-[13px] sm:text-sm leading-relaxed">
                                                        {renderFormattedText(
                                                            log.text || log.spokenText,
                                                            log.role === 'user'
                                                        )}
                                                    </p>

                                                    {/* Subtle Inner Subtext Footer */}
                                                    {log.role === 'model' && log.internalMonologue && (
                                                        <div className="mt-2.5 pt-2 border-t border-white/[0.06] text-[10px] text-zinc-500 italic flex items-center gap-1.5">
                                                            <BrainCircuit
                                                                size={11}
                                                                className="text-violet-400/70 flex-shrink-0"
                                                            />
                                                            <span>“{log.internalMonologue}”</span>
                                                        </div>
                                                    )}
                                                </div>
                                            </div>
                                        )
                                    )}
                                    <div ref={chatEndRef} className="h-4" />
                                </div>
                            )}

                            {/* ================================================
                                TAB 2: INTERACTIVE BIOLOGICAL BODY MAP
                               ================================================ */}
                            {rightTab === 'anatomy' && (
                                <div className="flex-1 overflow-y-auto p-5 space-y-4 custom-scrollbar">
                                    <div className="flex items-center justify-between gap-2">
                                        <div>
                                            <h4 className="text-xs font-black uppercase tracking-widest text-white">
                                                Species Anatomy & Body Map
                                            </h4>
                                            <p className="text-[11px] text-zinc-400">
                                                Tailored to {activeChar?.name}’s biology. Click any organ to trigger an in-character transition event.
                                            </p>
                                        </div>
                                        <span className="text-[10px] font-mono bg-violet-500/20 text-violet-300 px-2.5 py-1 rounded-lg ring-1 ring-violet-400/40 flex-shrink-0">
                                            {activeChar?.anatomyGraph?.length || 0} Chambers
                                        </span>
                                    </div>

                                    <AnatomySchematicSVG
                                        graph={activeChar?.anatomyGraph || []}
                                        currentLocationId={currentLocationId}
                                        charName={activeChar?.name}
                                        speciesCategory={activeChar?.speciesCategory}
                                        disabled={isGenerating}
                                        onNavigate={(targetNode) =>
                                            handleChat(null, null, targetNode.id)
                                        }
                                    />

                                    <div className="space-y-2">
                                        <span className="text-[10px] font-extrabold uppercase tracking-widest text-zinc-400 block">
                                            Anatomical Tract Directory
                                        </span>
                                        {(activeChar?.anatomyGraph || []).map((node) => {
                                            const isCurr = node.id === currentLocationId;
                                            return (
                                                <div
                                                    key={node.id}
                                                    className={`p-3 rounded-2xl border flex items-center justify-between gap-3 ${
                                                        isCurr
                                                            ? 'bg-violet-950/40 border-violet-400/60'
                                                            : 'bg-white/[0.03] border-white/10'
                                                    }`}
                                                >
                                                    <div className="min-w-0">
                                                        <div className="flex items-center gap-2 flex-wrap">
                                                            <span className="font-bold text-xs text-white truncate">
                                                                {node.name}
                                                            </span>
                                                            <span className="text-[9px] font-mono px-1.5 py-0.5 rounded bg-violet-950/70 text-violet-300 border border-violet-500/20">
                                                                {node.organType || 'Chamber'}
                                                            </span>
                                                            <span className="text-[9px] font-mono px-1.5 py-0.5 rounded bg-black/70 text-amber-300/90">
                                                                {node.temperature || '37.5°C'}
                                                            </span>
                                                            {isCurr && (
                                                                <span className="text-[9px] font-bold uppercase text-emerald-300">
                                                                    • Here
                                                                </span>
                                                            )}
                                                        </div>
                                                        <p className="text-[11px] text-zinc-400 truncate mt-1">
                                                            {node.isOutside
                                                                ? node.externalPrompt
                                                                : node.internalPrompt}
                                                        </p>
                                                    </div>
                                                    {!isCurr && (
                                                        <button
                                                            onClick={() =>
                                                                handleChat(null, null, node.id)
                                                            }
                                                            disabled={isGenerating}
                                                            className="px-3 py-1.5 rounded-xl bg-violet-500/25 hover:bg-violet-500 text-violet-100 text-[10px] font-bold uppercase tracking-wider flex-shrink-0 transition-all"
                                                        >
                                                            To {node.name}
                                                        </button>
                                                    )}
                                                </div>
                                            );
                                        })}
                                    </div>
                                </div>
                            )}

                            {/* ================================================
                                TAB 3: CHARACTER CODEX & MEMORY BANK
                               ================================================ */}
                            {rightTab === 'codex' && (
                                <div className="flex-1 overflow-y-auto p-5 space-y-4 custom-scrollbar">
                                    <div className="p-4 rounded-2xl bg-white/[0.03] border border-white/10 space-y-2">
                                        <span className="text-[10px] font-extrabold uppercase tracking-widest text-cyan-300 block">
                                            Psychology & Lore Profile
                                        </span>
                                        <p className="text-xs text-zinc-300 leading-relaxed">
                                            {activeChar?.dna}
                                        </p>
                                    </div>

                                    {activeChar?.dialogueStyleGuide && (
                                        <div className="p-4 rounded-2xl bg-white/[0.03] border border-white/10 space-y-1.5">
                                            <span className="text-[10px] font-extrabold uppercase tracking-widest text-violet-300 block">
                                                Dialogue & Speech Mannerisms
                                            </span>
                                            <p className="text-xs text-zinc-300 leading-relaxed">
                                                {activeChar.dialogueStyleGuide}
                                            </p>
                                        </div>
                                    )}

                                    <div className="p-3.5 rounded-2xl bg-white/[0.03] border border-white/10 space-y-1">
                                        <span className="text-[9px] font-extrabold uppercase tracking-widest text-amber-300 block">
                                            Locked Visual Art Style
                                        </span>
                                        <p className="text-[11px] text-zinc-300">
                                            {activeChar?.style}
                                        </p>
                                    </div>

                                    <div className="grid grid-cols-2 gap-3">
                                        <div className="p-3.5 rounded-2xl bg-white/[0.03] border border-white/10">
                                            <span className="text-[9px] font-extrabold uppercase tracking-widest text-zinc-400 block mb-1">
                                                Emotional State
                                            </span>
                                            <span className="text-xs font-bold text-white">
                                                {memoryState.psychologicalState || 'Composed'}
                                            </span>
                                        </div>
                                        <div className="p-3.5 rounded-2xl bg-white/[0.03] border border-white/10">
                                            <span className="text-[9px] font-extrabold uppercase tracking-widest text-zinc-400 block mb-1">
                                                Voice Synth
                                            </span>
                                            <span className="text-xs font-bold text-violet-300">
                                                {activeChar?.voice} ({activeChar?.speciesCategory})
                                            </span>
                                        </div>
                                    </div>

                                    <div className="p-4 rounded-2xl bg-white/[0.03] border border-white/10 space-y-2">
                                        <span className="text-[10px] font-extrabold uppercase tracking-widest text-violet-300 block">
                                            Remembered Moments (
                                            {(memoryState.keyMemories || []).length})
                                        </span>
                                        <div className="space-y-1.5 max-h-44 overflow-y-auto custom-scrollbar">
                                            {(memoryState.keyMemories || []).length > 0 ? (
                                                memoryState.keyMemories.map((mem, idx) => (
                                                    <div
                                                        key={idx}
                                                        className="text-[11px] text-zinc-300 bg-black/50 px-3 py-2 rounded-xl border border-white/5 flex items-start gap-2"
                                                    >
                                                        <span className="text-violet-400 font-mono text-[10px]">
                                                            #{idx + 1}
                                                        </span>
                                                        <span>{mem}</span>
                                                    </div>
                                                ))
                                            ) : (
                                                <p className="text-xs text-zinc-500">
                                                    No shared memories recorded yet.
                                                </p>
                                            )}
                                        </div>
                                    </div>

                                    <div className="pt-2 flex justify-end">
                                        <button
                                            onClick={() => handleDeleteEntity(activeChar.id)}
                                            className={`px-4 py-2.5 rounded-xl text-xs font-bold uppercase tracking-wider flex items-center gap-2 transition-all ${
                                                confirmDeleteId === activeChar.id
                                                    ? 'bg-red-600 text-white shadow-[0_0_20px_rgba(220,38,38,0.6)]'
                                                    : 'bg-rose-950/60 hover:bg-rose-900/80 text-rose-300 ring-1 ring-rose-500/40'
                                            }`}
                                        >
                                            <Trash2 size={14} />
                                            {confirmDeleteId === activeChar.id
                                                ? 'Click Again to Confirm Delete'
                                                : 'Delete Character'}
                                        </button>
                                    </div>
                                </div>
                            )}

                            {/* Contextual Dialogue & Roleplay Suggestions */}
                            {activeCharId && (
                                <div className="px-4 py-2.5 bg-black/75 border-t border-white/10 flex gap-2 overflow-x-auto custom-scrollbar">
                                    {dynamicSuggestions.length > 0 ? (
                                        dynamicSuggestions.map((suggestion, idx) => (
                                            <button
                                                key={idx}
                                                onClick={() => handleChat(null, suggestion)}
                                                disabled={isGenerating}
                                                className="px-3 py-1.5 bg-violet-950/50 hover:bg-violet-600/35 ring-1 ring-violet-400/35 text-violet-100 rounded-xl text-[11px] font-semibold whitespace-nowrap transition-all disabled:opacity-40 flex items-center gap-1.5"
                                            >
                                                <Sparkles size={11} className="text-violet-400" />
                                                {suggestion}
                                            </button>
                                        ))
                                    ) : (
                                        <>
                                            {deeperNode && (
                                                <button
                                                    onClick={() =>
                                                        handleChat(null, null, deeperNode.id)
                                                    }
                                                    disabled={isGenerating}
                                                    className="px-3 py-1.5 bg-rose-950/70 hover:bg-rose-800/80 ring-1 ring-rose-500/50 text-rose-100 rounded-xl text-[11px] font-bold whitespace-nowrap"
                                                >
                                                    ⬇️ To {deeperNode.name}
                                                </button>
                                            )}
                                            <button
                                                onClick={() =>
                                                    handleChat(
                                                        null,
                                                        'Say something friendly to break the ice'
                                                    )
                                                }
                                                disabled={isGenerating}
                                                className="px-3 py-1.5 bg-cyan-950/60 hover:bg-cyan-900/80 ring-1 ring-cyan-500/40 text-cyan-200 rounded-xl text-[11px] font-bold whitespace-nowrap"
                                            >
                                                💬 Chat Naturally
                                            </button>
                                        </>
                                    )}
                                </div>
                            )}

                            {/* Command Input Bar */}
                            <div className="p-3.5 sm:p-4 bg-black/95 border-t border-white/10 z-20">
                                <form onSubmit={(e) => handleChat(e)} className="flex gap-2">
                                    <button
                                        type="button"
                                        onClick={handleInsertActionSyntax}
                                        disabled={isGenerating}
                                        title="Wrap or insert **action** in double asterisks"
                                        className="px-3 rounded-2xl bg-violet-950/60 hover:bg-violet-600/35 ring-1 ring-violet-400/35 text-violet-200 text-[11px] font-mono font-bold transition-all disabled:opacity-40 flex-shrink-0"
                                    >
                                        **Action**
                                    </button>
                                    <input
                                        ref={chatInputRef}
                                        value={inputText}
                                        onChange={(e) => setInputText(e.target.value)}
                                        disabled={isGenerating}
                                        className="flex-1 bg-white/[0.05] ring-1 ring-white/15 rounded-2xl px-4 py-3.5 text-zinc-50 placeholder-zinc-500 focus:outline-none focus:ring-2 focus:ring-violet-500 transition-all text-xs font-medium disabled:opacity-40"
                                        placeholder={
                                            isDigested
                                                ? 'Use **actions** and dialogue from within...'
                                                : isInside
                                                ? `Talk or use **actions** inside ${currentNode?.name}...`
                                                : `Talk with ${activeChar?.name} or use **actions**...`
                                        }
                                    />
                                    <button
                                        type="submit"
                                        disabled={isGenerating || !inputText.trim()}
                                        className="bg-gradient-to-r from-violet-500 to-cyan-500 text-white px-5 sm:px-6 rounded-2xl disabled:opacity-30 transition-all hover:brightness-110 active:scale-95 flex items-center justify-center font-black tracking-widest uppercase text-xs shadow-lg"
                                    >
                                        <Send className="w-4 h-4 sm:mr-2" />
                                        <span className="hidden sm:inline">Transmit</span>
                                    </button>
                                </form>
                            </div>
                        </div>
                    )}
                </div>
            </div>

            <style>{`
                .custom-scrollbar::-webkit-scrollbar { width: 5px; height: 5px; }
                .custom-scrollbar::-webkit-scrollbar-track { background: transparent; }
                .custom-scrollbar::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.18); border-radius: 10px; }
                .custom-scrollbar::-webkit-scrollbar-thumb:hover { background: rgba(255,255,255,0.38); }
                .scanlines {
                    background: linear-gradient(to bottom, rgba(255,255,255,0), rgba(255,255,255,0) 50%, rgba(0,0,0,0.28) 50%, rgba(0,0,0,0.28));
                    background-size: 100% 4px;
                }
                @keyframes slowBreathe {
                    0%, 100% { transform: scale(1); }
                    50% { transform: scale(1.035); }
                }
                .animate-slow-breathe {
                    animation: slowBreathe 16s ease-in-out infinite;
                }
            `}</style>
        </div>
    );
}







