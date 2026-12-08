HiT MYANMAR  /  SOFTWARE DEVELOPER CAREER CAMP

# System တစ်ခုအတွက် Workflow Diagram ကို ချဉ်းကပ်ပုံ အဆင့်သုံးဆင့်

Three-Level Workflow Design Approach  |  Student Guide

System တစ်ခုအတွက် Workflow Diagram ရေးဆွဲရာမှာ Process အားလုံးကို တစ်ခါတည်း အသေးစိတ်ရေးဆွဲမယ့်အစား Business၊ System နဲ့ Feature ဆိုတဲ့ အဆင့်သုံးဆင့်ခွဲပြီး ချဉ်းကပ်နိုင်ပါတယ်။ ဒီ Guide မှာ Hotel Management System ကို ဥပမာအနေနဲ့ အသုံးပြုထားပါတယ်။

## Level 1 — Business & Feature Overview

### Main Question

What should we build? — ဘာတွေ တည်ဆောက်ရမလဲ။

### Explanation

လုပ်ငန်းအတွက် လိုအပ်တဲ့ Features တွေ၊ အသုံးပြုမယ့် User Roles တွေနဲ့ လုပ်ငန်းရည်ရွယ်ချက်တွေကို သတ်မှတ်ပါ။ ဥပမာ Hotel Management System မှာ Receptionist က Booking၊ Check-in နဲ့ Check-out ကို လုပ်ဆောင်ပြီး Admin က Room Configuration နဲ့ Reports တွေကို စီမံခန့်ခွဲပါမယ်။

### Sample Diagram

![Hotel management example diagram, level 1](../assets/three-level-workflow/business-feature-overview.png)

ဒီအဆင့်မှာ Feature အတွင်းပိုင်း လုပ်ဆောင်ပုံကို အသေးစိတ် မရေးဆွဲသေးပါဘူး။ ရရှိလာတဲ့ Diagram က Feature Overview Diagram ဖြစ်ပါတယ်။

## Level 2 — High-Level System Workflow

### Main Question

How does the overall system work? — System တစ်ခုလုံး ဘယ်လို အလုပ်လုပ်မလဲ။

### Explanation

User တွေ System ထဲကို ဘယ်လိုဝင်ရောက်ပြီး Features တွေကို အသုံးပြုမလဲဆိုတာ ရေးဆွဲပါ။ Hotel Management System မှာ Login ဝင်ပြီး Authentication စစ်ဆေးမယ်။ User Role အလိုက် သက်ဆိုင်ရာ Dashboard နဲ့ အသုံးပြုခွင့်ရှိတဲ့ Features တွေကို ပြသပေးမယ်။

### Sample Diagram

![Hotel management example diagram, level 2](../assets/three-level-workflow/system-workflow.png)

ဒီအဆင့်မှာ Authentication၊ Authorization၊ User Roles နဲ့ System Navigation တို့ကို အဓိကထားပြီး Feature အတွင်းပိုင်း Business Logic ကို နောက်အဆင့်မှာ ဆက်လက်ရေးဆွဲပါမယ်။

## Level 3 — Detailed Feature Workflow

### Main Question

How does each feature work? — Feature တစ်ခုချင်းစီ ဘယ်လို အလုပ်လုပ်မလဲ။

### Explanation

Feature တစ်ခုချင်းစီအတွက် Input၊ Process၊ Validation၊ Decision နဲ့ Output တွေကို သတ်မှတ်ပါ။ ဥပမာ Create Booking မှာ Arrival Date၊ Departure Date နဲ့ Guest Count ကို လက်ခံပြီး အခန်းလွတ်ရှိ၊ မရှိ စစ်ဆေးကာ Booking ပြုလုပ်ပါမယ်။

### Sample Diagram — Create Booking

![Hotel management example diagram, level 3](../assets/three-level-workflow/create-booking-workflow.png)

အခြား Features တွေကိုလည်း သက်ဆိုင်ရာ Business Requirements အပေါ် အခြေခံပြီး ဒီပုံစံအတိုင်း ရေးဆွဲနိုင်ပါတယ်။

## Summary — အနှစ်ချုပ်

အဆင့်တစ်ခုစီမှာ ဖြေဆိုရမယ့် မေးခွန်းနဲ့ ရရှိလာမယ့် ရလဒ်ကို အောက်ပါအတိုင်း မှတ်သားနိုင်ပါတယ်။

| Level | Main Question | Outcome |
| --- | --- | --- |
| 1. Business & Features | What should we build? | Feature overview |
| 2. System Workflow | How does the overall system work? | Main system WFD |
| 3. Feature Workflow | How does each feature work? | Detailed feature WFDs |

![Three-level workflow design summary diagram](../assets/three-level-workflow/workflow-summary.png)

အဆင့် (၁) မှာ ဘာတွေတည်ဆောက်ရမလဲဆိုတာ သတ်မှတ်ပြီး အဆင့် (၂) မှာ System တစ်ခုလုံးရဲ့ လုပ်ဆောင်ပုံကို ရေးဆွဲပါ။ အဆင့် (၃) မှာတော့ Feature တစ်ခုချင်းစီရဲ့ Business Logic ကို အသေးစိတ် ရေးဆွဲပါ။

မှတ်ချက် — ဒီအဆင့်သုံးဆင့်ဟာ တရားဝင်သတ်မှတ်ထားတဲ့ WFD Standard မဟုတ်ဘဲ ကျောင်းသားတွေအတွက် လက်တွေ့အသုံးချနိုင်တဲ့ ချဉ်းကပ်နည်းတစ်ခု ဖြစ်ပါတယ်။ Requirements ပြောင်းလဲလာရင် အဆင့်တွေကို ပြန်လည်ပြင်ဆင်နိုင်ပါတယ်။
