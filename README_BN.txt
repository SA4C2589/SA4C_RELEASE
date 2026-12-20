SA4C_RELEASE রিপোর জন্য নির্দেশনা (এই ফোল্ডারটা SA4CWEBVIEW-তে নয়, SA4C_RELEASE রিপোতে দিতে হবে)
===========================================================================================

১) রিলিজ দিলেই ওয়েবসাইটে সঙ্গে সঙ্গে অ্যাপ আনতে (ঐচ্ছিক, একবারের সেটআপ)
   ফাইল:  .github/workflows/notify-site.yml  -> SA4C_RELEASE রিপোতে পুশ করো।
   তারপর একটা টোকেন বানাও:
   - GitHub -> Settings -> Developer settings -> Personal access tokens -> Fine-grained tokens -> Generate new token
   - Repository access: Only select repositories -> শুধু SA4CWEBVIEW
   - Permissions -> Repository permissions -> Contents: Read and write
   - মেয়াদ রাখো ১ বছর। টোকেনটা কপি করো (কাউকে, এমনকি আমাকেও, দেখাবে না)।
   SA4C_RELEASE রিপোতে: Settings -> Secrets and variables -> Actions -> New repository secret
   - Name: SITE_TOKEN   Value: কপি করা টোকেন
   এটা না করলেও চলবে। তখন ওয়েবসাইট প্রতি ৫ মিনিটে নিজে থেকে নতুন রিলিজ দেখে নেয়।

২) প্লে-স্টোরের মতো সুন্দর দেখাতে রিলিজ দেওয়ার নিয়ম
   - Release title  = অ্যাপের নাম (যেমন: GitHub Customizer)
   - Tag            = সংস্করণ (যেমন: V_2.1.0)
   - Description    = আগে বাংলা বিবরণ, তারপর একটা লাইনে ---, তারপর ইংরেজি বিবরণ ("এই সংস্করণে নতুন কী" লিখতে পারো)
   - Attach files:
       * অ্যাপের .apk ফাইল (প্রয়োজনীয়)
       * icon.png          -> অ্যাপের আইকন (চৌকো ছবি, ৫১২x৫১২ ভালো)  [ঐচ্ছিক]
       * screenshot1.png, screenshot2.png ... -> স্ক্রিনশট (সর্বোচ্চ ৮টা)  [ঐচ্ছিক]
   আইকন না দিলে অ্যাপের নামের প্রথম অক্ষর দিয়ে রঙিন আইকন নিজে বানানো হয়।
   নতুন সংস্করণ সবার উপরে থাকে, পুরনোগুলো "আগের সংস্করণ" লেখার নিচে নেমে যায়।
