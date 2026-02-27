# hematology-quiz
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hematology Quiz - Hussein Ali</title>
    <style>
        :root { --blood-red: #a01a1a; --plasma-yellow: #fffdf2; --dark-blue: #2c3e50; }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Arial, sans-serif; background: #f4f4f9; padding: 20px; line-height: 1.6; }
        .container { max-width: 900px; margin: auto; }
        .header { background: var(--blood-red); color: white; padding: 30px; border-radius: 20px; text-align: center; box-shadow: 0 4px 15px rgba(0,0,0,0.2); margin-bottom: 30px; }
        .blood-icons { font-size: 2rem; margin-bottom: 10px; }
        
        .top-bar { display: flex; gap: 15px; margin-bottom: 20px; flex-wrap: wrap; }
        .score-box, .timer-box, .progress-box { background: var(--dark-blue); color: white; padding: 15px 20px; border-radius: 10px; text-align: center; font-size: 1.1rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
        .timer-box { background: #e74c3c; }
        .timer-box.warning { background: #f39c12; animation: blink 0.5s infinite; }
        @keyframes blink { 50% { opacity: 0.7; } }
        
        .progress-bar { width: 100%; height: 8px; background: #ddd; border-radius: 10px; overflow: hidden; margin-top: 8px; }
        .progress-fill { height: 100%; background: var(--blood-red); transition: width 0.3s ease; }
        
        .controls { display: flex; gap: 10px; margin-bottom: 20px; flex-wrap: wrap; }
        .btn-control { padding: 10px 20px; background: var(--blood-red); color: white; border: none; border-radius: 8px; cursor: pointer; font-weight: 600; transition: all 0.3s; }
        .btn-control:hover { background: #8b1515; transform: translateY(-2px); box-shadow: 0 4px 8px rgba(0,0,0,0.2); }
        .btn-control:disabled { background: #ccc; cursor: not-allowed; transform: none; }
        
        .question-card { background: white; padding: 25px; border-radius: 15px; margin-bottom: 25px; box-shadow: 0 2px 8px rgba(0,0,0,0.05); border-right: 5px solid var(--blood-red); }
        .question-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
        .question-text { font-size: 1.2rem; font-weight: 600; color: var(--dark-blue); flex: 1; }
        .question-status { font-size: 0.9rem; color: #666; background: #f0f0f0; padding: 5px 10px; border-radius: 20px; }
        .option { display: block; padding: 12px 20px; margin: 10px 0; border: 2px solid #eee; border-radius: 10px; cursor: pointer; transition: all 0.2s ease; background: #fff; }
        .option:hover { background: #f9f9f9; border-color: var(--blood-red); }
        .correct { background: #d4edda !important; border-color: #28a745 !important; color: #155724; font-weight: bold; }
        .wrong { background: #f8d7da !important; border-color: #dc3545 !important; color: #721c24; }
        .disabled { pointer-events: none; }
        .explanation { margin-top: 15px; padding: 12px; background: #e8f4f8; border-left: 4px solid #3498db; border-radius: 5px; display: none; }
        .explanation.show { display: block; }
        
        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); z-index: 2000; align-items: center; justify-content: center; }
        .modal.active { display: flex; }
        .modal-content { background: white; padding: 40px; border-radius: 20px; text-align: center; max-width: 500px; box-shadow: 0 10px 40px rgba(0,0,0,0.3); }
        .final-score { font-size: 3rem; font-weight: bold; color: var(--blood-red); margin: 20px 0; }
        .performance { font-size: 1.5rem; font-weight: 600; color: #333; margin: 20px 0; }
        .performance.excellent { color: #28a745; }
        .performance.good { color: #17a2b8; }
        .performance.fair { color: #f39c12; }
        .performance.poor { color: #dc3545; }
        .modal-buttons { display: flex; gap: 10px; justify-content: center; margin-top: 30px; }
        .btn-modal { padding: 12px 30px; font-size: 1rem; background: var(--blood-red); color: white; border: none; border-radius: 8px; cursor: pointer; font-weight: 600; }
        .btn-modal:hover { background: #8b1515; }
        
        footer { background: var(--dark-blue); color: white; text-align: center; padding: 20px; border-radius: 15px; margin-top: 40px; }
        
        .question-nav { display: grid; grid-template-columns: repeat(auto-fill, minmax(40px, 1fr)); gap: 5px; margin: 20px 0; padding: 15px; background: #f9f9f9; border-radius: 10px; }
        .nav-btn { width: 40px; height: 40px; border: 2px solid #ddd; border-radius: 5px; background: white; cursor: pointer; font-weight: 600; font-size: 0.8rem; transition: all 0.2s; }
        .nav-btn.answered { background: #28a745; color: white; border-color: #28a745; }
        .nav-btn.current { background: var(--blood-red); color: white; border-color: var(--blood-red); }
        .nav-btn:hover { transform: scale(1.1); }
        
        @media (max-width: 768px) {
            .top-bar { flex-direction: column; }
            .controls { flex-direction: column; }
            .btn-control { width: 100%; }
            .question-header { flex-direction: column; align-items: flex-start; gap: 10px; }
        }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <div class="blood-icons">🩸 🧬 🔬</div>
        <h1>Hematology Interactive Quiz</h1>
        <p>Comprehensive Review (100 MCQ) for Internal Medicine</p>
    </div>

    <div class="top-bar" id="topBar">
        <div class="score-box">
            Score: <span id="currentScore">0</span> / 100
        </div>
        <div class="progress-box">
            Progress: <span id="progressCount">0</span>/100
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill" style="width: 0%"></div>
            </div>
        </div>
        <div class="timer-box" id="timerBox">
            <div>Time: <span id="timerDisplay">--:--</span></div>
        </div>
    </div>

    <div class="controls">
        <button class="btn-control" onclick="toggleTimer()">Start Timer</button>
        <button class="btn-control" onclick="resetQuiz()">Reset Quiz</button>
        <button class="btn-control" onclick="toggleNavigator()">Show Navigator</button>
        <button class="btn-control" id="submitBtn" onclick="submitQuiz()" disabled>Submit Quiz</button>
    </div>

    <div class="question-nav" id="questionNav" style="display: none;"></div>

    <div id="quiz-content"></div>

    <footer>
        <p>Programmed by: Hussein Ali</p>
        <p>© 2026 Medical Student Education Project</p>
    </footer>
</div>

<!-- Results Modal -->
<div class="modal" id="resultsModal">
    <div class="modal-content">
        <h2>Quiz Complete! 🎉</h2>
        <div class="final-score" id="finalScore">0%</div>
        <div class="performance" id="performanceText"></div>
        <p id="feedbackText"></p>
        <div class="modal-buttons">
            <button class="btn-modal" onclick="resetQuiz()">Try Again</button>
            <button class="btn-modal" onclick="downloadResults()">Download Results</button>
        </div>
    </div>
</div>

<script>
const quizData = [
    { q: "What is the definition of Hematology?", a: ["Study of the heart", "Branch concerned with blood and blood-forming organs", "Study of the skin", "Treatment of eyes"], c: 1, e: "Hematology is the medical specialty that focuses on the study, diagnosis, and treatment of blood and blood-forming organ diseases." },
    { q: "What percentage of blood is Plasma?", a: ["45%", "1%", "55%", "90%"], c: 2, e: "Plasma comprises approximately 55% of blood volume, while the remaining 45% consists of blood cells (RBCs, WBCs, and platelets)." },
    { q: "Which component is in the 'Buffy Coat'?", a: ["Red blood cells", "Plasma", "Platelets and Leukocytes", "Water"], c: 2, e: "The Buffy Coat is the layer between RBCs and plasma that contains WBCs and platelets when blood is centrifuged." },
    { q: "Primary function of Red Blood Cells is to carry oxygen via:", a: ["Albumin", "Hemoglobin", "Platelets", "Interleukins"], c: 1, e: "Hemoglobin is the iron-containing protein in RBCs that binds and transports oxygen throughout the body." },
    { q: "Which element is critical for hemostasis (blood clotting)?", a: ["WBCs", "Plasma", "Platelets (Thrombocytes)", "Electrolytes"], c: 2, e: "Platelets are essential for hemostasis as they aggregate to form initial clots and activate coagulation cascades." },
    { q: "The liquid component of blood is called:", a: ["Serum", "Buffy coat", "Plasma", "Medulla"], c: 2, e: "Plasma is the liquid component containing water, proteins (albumin, clotting factors), glucose, and ions." },
    { q: "Physiologic process of formation of blood cells is:", a: ["Hemolysis", "Hemostasis", "Hematopoiesis", "Phagocytosis"], c: 2, e: "Hematopoiesis is the continuous process of blood cell formation occurring mainly in the bone marrow." },
    { q: "In the 1st quarter of gestation, hematopoiesis occurs in:", a: ["Liver", "Yolk sac", "Spleen", "Bone marrow"], c: 1, e: "During early fetal development (1st trimester), hematopoiesis begins in the yolk sac." },
    { q: "At the time of birth, where are nearly all blood cells produced?", a: ["Liver", "Spleen", "Bone marrow", "Kidney"], c: 2, e: "By birth, the bone marrow is the primary site of hematopoiesis for nearly all blood cell types." },
    { q: "Formation of blood outside the bone marrow in disease is called:", a: ["Medullary", "Extramedullary", "Hemostatic", "Malignant"], c: 1, e: "Extramedullary hematopoiesis occurs when blood cells form outside the bone marrow, typically in liver and spleen during disease." },
    { q: "What is the primary site of Erythropoietin (EPO) production?", a: ["Liver", "Spleen", "Kidneys", "Bone marrow"], c: 2, e: "The kidneys produce approximately 90% of EPO, with small amounts from the liver." },
    { q: "What is the main stimulus for EPO production?", a: ["High blood sugar", "Tissue hypoxia", "Infection", "High iron"], c: 1, e: "Tissue hypoxia is the primary stimulus for EPO production, triggering increased RBC production." },
    { q: "Daily production of new blood cells is more than:", a: ["10 billion", "50 billion", "100 billion", "200 billion"], c: 3, e: "The bone marrow produces over 200 billion new blood cells daily to maintain homeostasis." },
    { q: "Active sites of adult hematopoiesis include:", a: ["Hands/Feet", "Liver/Spleen", "Skull/Pelvis/Sternum", "Lungs"], c: 2, e: "Adult red marrow is found in flat bones including the skull, pelvis, sternum, and vertebrae." },
    { q: "Which cells in the liver produce small amounts of EPO?", a: ["Hepatocytes", "Kupffer cells", "Stem cells", "Fibroblasts"], c: 1, e: "Hepatocytes in the liver produce approximately 10% of total EPO under hypoxic conditions." },
    { q: "Thrombopoietin (TPO) stimulates the production of:", a: ["RBCs", "WBCs", "Platelets", "Albumin"], c: 2, e: "TPO is the primary regulator of megakaryopoiesis and platelet production." },
    { q: "All blood cells are derived from cells called:", a: ["Pronormoblasts", "Pluripotent hematopoietic stem cells", "Reticulocytes", "Lymphocytes"], c: 1, e: "Pluripotent hematopoietic stem cells (HSCs) are the progenitors of all blood cell lineages." },
    { q: "Average erythrocyte lifespan in healthy adults is:", a: ["30 days", "60 days", "90 days", "120 days"], c: 3, e: "Normal RBCs have a lifespan of approximately 120 days (4 months) in circulation." },
    { q: "Fetal RBCs have a shorter lifespan of approximately:", a: ["20-40 days", "70-90 days", "120 days", "150 days"], c: 0, e: "Fetal RBCs have a lifespan of 20-40 days, much shorter than adult RBCs." },
    { q: "Core component of Heme is:", a: ["Copper", "Vitamin B12", "Iron", "Folate"], c: 2, e: "Iron is the central element of the heme molecule that binds oxygen in hemoglobin." },
    { q: "Iron deficiency typically leads to which anemia?", a: ["Microcytic hypochromic", "Macrocytic", "Normocytic", "Pernicious"], c: 0, e: "Iron deficiency causes microcytic (small cell) and hypochromic (pale) anemia due to insufficient hemoglobin production." },
    { q: "Vitamin B12 is essential for synthesis of:", a: ["Hemoglobin", "DNA", "Platelets", "Proteins"], c: 1, e: "B12 is a coenzyme essential for DNA synthesis and methylation reactions in rapidly dividing cells." },
    { q: "B12 deficiency causes macrocytic anemia WITH:", a: ["Skin rash", "Fever", "Neurologic symptoms", "Bone pain"], c: 2, e: "B12 deficiency causes both macrocytic anemia and neurologic symptoms due to myelin damage." },
    { q: "Folate deficiency causes macrocytic anemia WITHOUT:", a: ["Fatigue", "Neurologic signs", "Large cells", "DNA issues"], c: 1, e: "Folate deficiency causes macrocytic anemia without neurologic signs (unlike B12 deficiency)." },
    { q: "Primary site of RBC clearance is the:", a: ["Kidney", "Liver", "Spleen", "Lungs"], c: 2, e: "The spleen is the primary organ for RBC removal, where macrophages destroy senescent cells." },
    { q: "Hemoglobin breaks down into Heme and:", a: ["Ferritin", "Globin", "Bilirubin", "Water"], c: 1, e: "Hemoglobin is broken into globin chains (amino acids) and heme groups." },
    { q: "Heme is converted to Biliverdin and then to:", a: ["Ferritin", "Bilirubin (unconjugated)", "Iron", "Transferrin"], c: 1, e: "Heme is degraded to biliverdin, which is then converted to unconjugated bilirubin." },
    { q: "Iron binds to which protein for transport to the BM?", a: ["Ferritin", "Transferrin", "Albumin", "Haptoglobin"], c: 1, e: "Transferrin is the primary iron transport protein that carries iron from stores to the bone marrow." },
    { q: "Iron is stored in the liver as:", a: ["Transferrin", "Heme", "Ferritin", "Biliverdin"], c: 2, e: "Ferritin is the storage form of iron in hepatocytes and can be measured to assess iron stores." },
    { q: "HbA1c reflects average glycemia over:", a: ["1 week", "1 month", "2-3 months", "6 months"], c: 2, e: "HbA1c reflects average blood glucose over 2-3 months, the typical lifespan of RBCs." },
    { q: "Small, pinpoint spots less than 3 mm in diameter are:", a: ["Purpura", "Ecchymosis", "Petechiae", "Hematoma"], c: 2, e: "Petechiae are small red/purple spots <3mm caused by capillary bleeding, often indicating thrombocytopenia." },
    { q: "A large, flat area of bleeding >10 mm (bruise) is:", a: ["Petechiae", "Purpura", "Ecchymosis", "Pustule"], c: 2, e: "Ecchymosis (bruising) is bleeding >10mm that appears as large flat areas of discoloration." },
    { q: "Bleeding into joints is called:", a: ["Hemarthrosis", "Hematoma", "Petechiae", "Thrombosis"], c: 0, e: "Hemarthrosis is bleeding into joint spaces, commonly seen in hemophilia and other coagulopathies." },
    { q: "MCV test is used to classify anemia by:", a: ["Cell number", "Cell size", "Hemoglobin color", "Iron level"], c: 1, e: "MCV (Mean Corpuscular Volume) measures average RBC size to classify anemia as microcytic, normocytic, or macrocytic." },
    { q: "Reticulocytes are:", a: ["Mature WBCs", "Immature anucleate RBCs", "Cancer cells", "Blood proteins"], c: 1, e: "Reticulocytes are young RBCs that still contain ribosomes and RNA; they mature into RBCs in 1-2 days." },
    { q: "Reticulocyte count increases in cases of:", a: ["Marrow failure", "Nutritional deficiency", "Hemolysis or blood loss", "Old age"], c: 2, e: "Reticulocytes increase as a compensatory response to hemolysis or blood loss." },
    { q: "Test to monitor Warfarin therapy and extrinsic pathway:", a: ["aPTT", "PT/INR", "Bleeding time", "D-dimer"], c: 1, e: "PT/INR monitors extrinsic pathway and is used to adjust Warfarin dosing." },
    { q: "Test to monitor Hemophilia and intrinsic pathway:", a: ["PT/INR", "aPTT", "Fibrinogen", "Ferritin"], c: 1, e: "aPTT (activated Partial Thromboplastin Time) monitors the intrinsic and common pathways." },
    { q: "Raised D-dimer suggests:", a: ["Anemia", "Iron deficiency", "Thrombosis or DIC", "Infection"], c: 2, e: "Elevated D-dimer indicates active thrombin generation, seen in DVT, PE, and DIC." },
    { q: "Test used to identify sickle cell disease or thalassemia:", a: ["CBC", "Flow cytometry", "Hemoglobin electrophoresis", "Iron studies"], c: 2, e: "Hemoglobin electrophoresis separates different hemoglobin types and identifies hemoglobinopathies." },
    { q: "Direct Coombs (DAT) test detects antibodies on:", a: ["WBCs", "Platelets", "RBC surface", "Plasma"], c: 2, e: "DAT detects antibodies and complement bound to RBC membranes in autoimmune hemolytic anemia." },
    { q: "Which nutrient protects RBC membranes from oxidative damage?", a: ["Iron", "Vitamin E", "Copper", "B6"], c: 1, e: "Vitamin E is an antioxidant that protects RBC membranes from oxidative stress." },
    { q: "Sideroblastic anemia is associated with deficiency of:", a: ["B12", "Folate", "Vitamin B6", "Vitamin C"], c: 2, e: "Vitamin B6 (pyridoxine) deficiency causes sideroblastic anemia with iron accumulation in mitochondria." },
    { q: "Low ferritin levels diagnostic for:", a: ["B12 deficiency", "Iron deficiency", "Hemolysis", "Thrombosis"], c: 1, e: "Ferritin is a sensitive indicator of iron stores; low levels indicate iron deficiency." },
    { q: "Schistocytes on a smear indicate:", a: ["Liver disease", "Thalassemia", "Microangiopathic hemolytic anemia", "Infection"], c: 2, e: "Schistocytes (fragmented RBCs) indicate mechanical destruction in MAHA (HUS, TTP, DIC)." },
    { q: "Howell-Jolly bodies are found in:", a: ["Sickle cell", "Asplenia or hyposplenism", "Iron overload", "Smoking"], c: 1, e: "Howell-Jolly bodies are remnant nuclear material found after splenectomy or in asplenia." },
    { q: "Flow cytometry tells us about the cell's:", a: ["DNA damage", "Immunophenotype", "Size only", "Iron storage"], c: 1, e: "Flow cytometry analyzes cell surface antigens to determine immunophenotype and identify abnormal populations." },
    { q: "Cytogenetics tells us about the cell's:", a: ["Shape", "Metabolism", "Chromosomal abnormalities", "Vitamin levels"], c: 2, e: "Cytogenetics examines chromosomal structure and identifies genetic abnormalities like translocations in leukemia." },
    { q: "Smoking causes mild polycythemia due to:", a: ["Nicotine", "Carbon monoxide binding", "Vitamin C loss", "High appetite"], c: 1, e: "Carbon monoxide from smoking binds hemoglobin, causing tissue hypoxia and compensatory EPO release." },
    { q: "Pica (craving non-food) is seen in:", a: ["B12 deficiency", "Iron deficiency", "Hemolysis", "Leukemia"], c: 1, e: "Pica is a classic sign of iron deficiency, likely due to altered taste and nutritional deficiency." },
    { q: "Chronic Kidney Disease causes anemia due to:", a: ["Iron loss", "EPO deficiency", "High sugar", "Infection"], c: 1, e: "CKD causes anemia because damaged kidneys cannot produce sufficient EPO." },
    { q: "Inflammatory cytokines (IL-6) increase levels of:", a: ["EPO", "Iron", "Hepcidin", "B12"], c: 2, e: "Hepcidin, an acute phase reactant, increases with inflammation and reduces iron absorption." },
    { q: "Target cells on blood smear are common in:", a: ["Hemophilia", "Thalassemia and liver disease", "B12 deficiency", "Normal blood"], c: 1, e: "Target cells (codocytes) are seen in thalassemia and liver disease due to abnormal hemoglobin/lipid distribution." },
    { q: "Yellow marrow is composed of:", a: ["Stem cells", "Fat cells", "Active RBCs", "Water"], c: 1, e: "Yellow marrow is inactive bone marrow composed mainly of adipose tissue." },
    { q: "Thyroid hormones enhance:", a: ["Iron absorption", "EPO sensitivity", "WBC death", "Platelet size"], c: 1, e: "Thyroid hormones increase metabolic rate and enhance erythropoietic response to EPO." },
    { q: "Androgens stimulate production of:", a: ["EPO", "Insulin", "Antibodies", "Bile"], c: 0, e: "Androgens directly stimulate EPO production and hematopoiesis." },
    { q: "Hemoglobin broken into Globin results in:", a: ["Iron", "Bilirubin", "Amino acids", "Fat"], c: 2, e: "Globin chains are broken down into amino acids that are recycled in protein synthesis." },
    { q: "B-symptoms (night sweats/weight loss) suggest:", a: ["Iron deficiency", "Lymphoma", "Hemophilia", "Smoking"], c: 1, e: "B-symptoms (fever, night sweats, weight loss) are systemic signs suggestive of lymphoma or malignancy." },
    { q: "Aged RBCs display 'eat-me' signals like exposed:", a: ["Glucose", "Phosphatidylserine", "Hemoglobin", "Albumin"], c: 1, e: "Phosphatidylserine externalization on aged RBCs marks them for recognition and removal by splenic macrophages." },
    { q: "Aged RBCs become less:", a: ["Flexible", "Large", "Red", "Active"], c: 0, e: "Senescent RBCs lose membrane flexibility and cannot deform through splenic sinusoids." },
    { q: "Copper is a cofactor for iron oxidation via:", a: ["Albumin", "Ceruloplasmin", "EPO", "Ferritin"], c: 1, e: "Ceruloplasmin contains copper and is essential for iron oxidation and mobilization." },
    { q: "Aged RBCs must navigate narrow splenic sinusoids of:", a: ["1 µm", "3 µm", "8 µm", "15 µm"], c: 1, e: "Splenic sinusoids are approximately 3 micrometers wide; rigid RBCs cannot pass and are removed." },
    { q: "Medullary hematopoiesis takes place in:", a: ["Liver", "Bone marrow", "Spleen", "Lymph nodes"], c: 1, e: "Medullary hematopoiesis refers to blood cell production within the bone marrow." },
    { q: "Which vitamin is needed for DNA/RNA synthesis in erythroblasts?", a: ["Vitamin A", "Vitamin E", "Folate (B9)", "Vitamin K"], c: 2, e: "Folate is essential as a coenzyme for nucleotide synthesis in rapidly dividing erythroblasts." },
    { q: "G-CSF acts directly on:", a: ["RBCs", "Hematopoietic subpopulations", "Platelets", "Liver cells"], c: 1, e: "G-CSF (Granulocyte-Colony Stimulating Factor) stimulates neutrophil production and mobilization." },
    { q: "Hypoxia-inducible factor (HIF) is degraded under:", a: ["Normal oxygen tension", "Severe hypoxia", "Exercise", "Sleep"], c: 0, e: "HIF is stabilized under hypoxia and degraded under normal oxygen, triggering EPO production." },
    { q: "Erythropoiesis occurs primarily in:", a: ["Liver", "Bone marrow", "Kidneys", "Spleen"], c: 1, e: "The bone marrow is the primary site where erythropoiesis (RBC production) occurs in adults." },
    { q: "Unconjugated bilirubin is a product of:", a: ["Globin breakdown", "Heme breakdown", "Iron storage", "Vitamin B12"], c: 1, e: "Heme is converted to biliverdin and then to unconjugated bilirubin in the spleen." },
    { q: "Transferrin transports iron to the:", a: ["Liver", "Bone marrow", "Kidney", "Lungs"], c: 1, e: "Transferrin carries iron to the bone marrow for incorporation into new hemoglobin molecules." },
    { q: "High MCV + low B12 indicates:", a: ["Iron deficiency", "Pernicious anemia", "Sickle cell", "Thalassemia"], c: 1, e: "Macrocytic RBCs with B12 deficiency is classic for pernicious anemia or other B12 deficiency anemias." },
    { q: "Neonatal jaundice is caused by higher load of:", a: ["Iron", "Bilirubin", "EPO", "WBCs"], c: 1, e: "Neonatal jaundice results from increased bilirubin production due to shorter fetal RBC lifespan." },
    { q: "HbA1c may be falsely low in cases of:", a: ["Iron deficiency", "Hemolysis", "Old age", "High altitude"], c: 1, e: "Hemolysis shortens RBC survival, reducing HbA1c independent of actual glucose control." },
    { q: "Hemophilic patients usually have bleeding into:", a: ["Skin (pinpoint)", "Joints/Deep tissues", "Lungs", "Brain only"], c: 1, e: "Hemophilia causes deep tissue and joint bleeding (hemarthrosis) rather than petechiae." },
    { q: "Hematologic diseases often present with signs of:", a: ["Dysfunction in blood components", "Broken bones", "Eye redness", "Hearing loss"], c: 0, e: "Hematologic disorders manifest through dysfunction of blood production, clotting, or cell destruction." },
    { q: "Pluripotent hematopoietic stem cells can produce:", a: ["Only RBCs", "Many cell types", "Only WBCs", "Only Platelets"], c: 1, e: "HSCs are multipotent and can differentiate into all lineages of blood cells." },
    { q: "In pregnancy (2nd quarter), where is the main site of formation?", a: ["Yolk sac", "Liver", "Bone marrow", "Lungs"], c: 1, e: "During the second trimester, the liver becomes the main site of hematopoiesis." },
    { q: "Plasma is mostly made of:", a: ["Proteins", "Electrolytes", "Water", "Gases"], c: 2, e: "Water comprises approximately 90% of plasma, with proteins, ions, and nutrients making up the rest." },
    { q: "Hematologic disorders can arise from production:", a: ["Defects", "Excessive destruction", "Malignant transformation", "All of the above"], c: 3, e: "Hematologic diseases result from impaired production, excessive destruction, or malignant transformation." },
    { q: "Active bone marrow is enriched with:", a: ["Air", "Blood vessels and capillaries", "Only fat", "Nerves only"], c: 1, e: "Red/active marrow is highly vascularized with extensive capillary networks to support hematopoiesis." },
    { q: "Kupffer cells produce small amounts of:", a: ["B12", "EPO", "Iron", "Platelets"], c: 1, e: "Hepatic Kupffer cells produce approximately 10% of total body EPO under hypoxic conditions." },
    { q: "Interleukins control aspects of hematopoiesis and:", a: ["Digestion", "Immune response", "Vision", "Muscle growth"], c: 1, e: "Interleukins (IL-3, IL-6, GM-CSF) regulate both hematopoiesis and immune cell activation." },
    { q: "Disruption in RBC production can lead to anemia or:", a: ["Leukemia", "Polycythemia", "Hemophilia", "Thrombosis"], c: 1, e: "Excessive RBC production results in polycythemia (elevated hemoglobin and hematocrit)." },
    { q: "Bone marrow produces 200 billion new cells:", a: ["Per week", "Per month", "Every day", "Every year"], c: 2, e: "The bone marrow produces approximately 200 billion red blood cells daily in healthy adults." },
    { q: "Iron deficiency anemia is small cells called:", a: ["Microcytic", "Macrocytic", "Normocytic", "Giant"], c: 0, e: "Iron deficiency produces microcytic RBCs (MCV <80) due to reduced hemoglobin synthesis." },
    { q: "B12 deficiency anemia is large cells called:", a: ["Microcytic", "Macrocytic", "Hypochromic", "Normal"], c: 1, e: "B12 deficiency causes macrocytic anemia (MCV >100) with impaired DNA synthesis." },
    { q: "Vitamin E protects RBCs from:", a: ["Bacteria", "Oxidative damage", "Virus", "Sugar"], c: 1, e: "Vitamin E is a powerful antioxidant that prevents lipid peroxidation in RBC membranes." },
    { q: "Secondary polycythemia at high altitude is due to:", a: ["Less iron", "More EPO", "Less WBCs", "More sleep"], c: 1, e: "High altitude causes tissue hypoxia, triggering increased EPO production and RBC production." },
    { q: "Compensatory erythrocytosis is seen in:", a: ["Iron deficiency", "Chronic lung/heart disease", "Hemophilia", "Blood loss"], c: 1, e: "Chronic hypoxia from lung or heart disease stimulates compensatory EPO-mediated RBC production." },
    { q: "Senescent RBCs are:", a: ["New", "Aged/Damaged", "Cancerous", "Healthy"], c: 1, e: "Senescent RBCs are aged cells at the end of their 120-day lifespan showing signs of damage." },
    { q: "Unexplained DVT in young patients suggests:", a: ["Anemia", "Factor V Leiden / Thrombosis", "Iron loss", "Leukemia"], c: 1, e: "Factor V Leiden and other inherited thrombophilias should be investigated in young DVT patients." },
    { q: "Leukopenia increases risk of:", a: ["Bleeding", "Infection", "Clotting", "Iron loss"], c: 1, e: "Low WBC counts increase susceptibility to bacterial, fungal, and viral infections." },
    { q: "Hematology branch concerned with study, diagnosis, and:", a: ["Prevention", "Surgery", "Psychology", "Radiology"], c: 0, e: "Hematology is concerned with study, diagnosis, and treatment of blood and blood-forming disorders." },
    { q: "Ferritin is the storage form of:", a: ["B12", "Folate", "Iron", "Oxygen"], c: 2, e: "Ferritin is an iron-storage protein found primarily in hepatocytes and macrophages." },
    { q: "PT/INR test monitors which pathway?", a: ["Intrinsic", "Extrinsic", "Common", "None"], c: 1, e: "PT/INR specifically tests the extrinsic pathway (Factor VII) and common pathway." },
    { q: "Howell-Jolly bodies are seen after:", a: ["Splenectomy", "B12 injection", "Blood donation", "Eating iron"], c: 0, e: "Splenectomy removes the organ responsible for removing Howell-Jolly bodies." },
    { q: "Aged RBCs have loss of membrane:", a: ["Color", "Deformability/Flexibility", "Iron", "Water"], c: 1, e: "Senescent RBCs lose membrane flexibility and cannot deform through splenic sinusoids." },
    { q: "Purpura size is between:", a: ["<3mm", "3-10mm", ">10mm", "10cm"], c: 1, e: "Purpura is bleeding between 3-10mm; smaller is petechiae, larger is ecchymosis." },
    { q: "Heme is converted to Biliverdin by which organ primarily?", a: ["Kidney", "Spleen", "Heart", "Lungs"], c: 1, e: "The spleen, through macrophages, converts heme to biliverdin via heme oxygenase." },
    { q: "Target cells are seen in Thalassemia and:", a: ["Lung disease", "Liver disease", "Heart disease", "Skin disease"], c: 1, e: "Target cells are characteristic of both thalassemia and liver disease (abnormal lipid/protein ratios)." },
    { q: "Programmed by:", a: ["Ali Hussein", "Hussein Ali", "Ahmed Ali", "Zaid Ali"], c: 1, e: "This quiz was created and programmed by Hussein Ali for medical education." }
];

const quizContainer = document.getElementById('quiz-content');
let score = 0;
let timerInterval = null;
let timerRunning = false;
let timeElapsed = 0;
const answeredQuestions = new Set();
let currentQuestion = 0;

function loadQuiz() {
    quizData.forEach((item, index) => {
        const card = document.createElement('div');
        card.className = 'question-card';
        card.id = `q-${index}`;
        
        const header = document.createElement('div');
        header.className = 'question-header';
        
        const qText = document.createElement('div');
        qText.className = 'question-text';
        qText.innerText = `${index + 1}. ${item.q}`;
        
        const status = document.createElement('div');
        status.className = 'question-status';
        status.id = `status-${index}`;
        status.innerText = '◯ Unanswered';
        
        header.appendChild(qText);
        header.appendChild(status);
        card.appendChild(header);

        item.a.forEach((opt, optIdx) => {
            const btn = document.createElement('div');
            btn.className = 'option';
            btn.innerText = opt;
            btn.onclick = () => checkAnswer(index, optIdx, btn, card);
            card.appendChild(btn);
        });

        const explanation = document.createElement('div');
        explanation.className = 'explanation';
        explanation.innerHTML = `<strong>Explanation:</strong> ${item.e}`;
        card.appendChild(explanation);

        quizContainer.appendChild(card);
    });
    buildNavigator();
}

function buildNavigator() {
    const nav = document.getElementById('questionNav');
    quizData.forEach((_, index) => {
        const btn = document.createElement('button');
        btn.className = 'nav-btn';
        btn.innerText = index + 1;
        btn.onclick = () => scrollToQuestion(index);
        btn.id = `nav-${index}`;
        nav.appendChild(btn);
    });
}

function scrollToQuestion(index) {
    const card = document.getElementById(`q-${index}`);
    card.scrollIntoView({ behavior: 'smooth', block: 'center' });
}

function checkAnswer(qIdx, selectedIdx, btn, card) {
    if (answeredQuestions.has(qIdx)) return;
    
    const correctIdx = quizData[qIdx].c;
    const options = card.getElementsByClassName('option');
    const explanation = card.querySelector('.explanation');

    if (selectedIdx === correctIdx) {
        btn.classList.add('correct');
        score++;
        document.getElementById('currentScore').innerText = score;
    } else {
        btn.classList.add('wrong');
        options[correctIdx].classList.add('correct');
    }

    explanation.classList.add('show');
    answeredQuestions.add(qIdx);
    
    // Update status
    const status = document.getElementById(`status-${qIdx}`);
    status.innerText = '✓ Answered';
    status.style.background = '#d4edda';
    
    // Update navigator
    document.getElementById(`nav-${qIdx}`).classList.add('answered');
    
    // Update progress
    updateProgress();
    
    // Disable all options
    Array.from(options).forEach(opt => opt.classList.add('disabled'));
}

function updateProgress() {
    const answered = answeredQuestions.size;
    document.getElementById('progressCount').innerText = answered;
    const percent = (answered / 100) * 100;
    document.getElementById('progressFill').style.width = percent + '%';
    
    if (answered === 100) {
        document.getElementById('submitBtn').disabled = false;
    }
}

function toggleTimer() {
    const btn = event.target;
    const timerBox = document.getElementById('timerBox');
    
    if (!timerRunning) {
        timerRunning = true;
        btn.innerText = 'Stop Timer';
        timerInterval = setInterval(() => {
            timeElapsed++;
            updateTimerDisplay();
        }, 1000);
    } else {
        timerRunning = false;
        btn.innerText = 'Start Timer';
        clearInterval(timerInterval);
    }
}

function updateTimerDisplay() {
    const minutes = Math.floor(timeElapsed / 60);
    const seconds = timeElapsed % 60;
    const display = `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
    document.getElementById('timerDisplay').innerText = display;
    
    // Warning at 1 hour
    const timerBox = document.getElementById('timerBox');
    if (timeElapsed === 3600) {
        timerBox.classList.add('warning');
    }
}

function toggleNavigator() {
    const nav = document.getElementById('questionNav');
    nav.style.display = nav.style.display === 'none' ? 'grid' : 'none';
}

function resetQuiz() {
    score = 0;
    answeredQuestions.clear();
    timeElapsed = 0;
    timerRunning = false;
    clearInterval(timerInterval);
    
    document.getElementById('currentScore').innerText = '0';
    document.getElementById('progressCount').innerText = '0';
    document.getElementById('progressFill').style.width = '0%';
    document.getElementById('timerDisplay').innerText = '--:--';
    document.getElementById('submitBtn').disabled = true;
    document.getElementById('timerBox').classList.remove('warning');
    
    document.querySelectorAll('.question-card').forEach((card, idx) => {
        card.querySelectorAll('.option').forEach(opt => {
            opt.classList.remove('correct', 'wrong', 'disabled');
        });
        card.querySelector('.explanation').classList.remove('show');
        document.getElementById(`status-${idx}`).innerText = '◯ Unanswered';
        document.getElementById(`status-${idx}`).style.background = '#fff';
        document.getElementById(`nav-${idx}`).classList.remove('answered');
    });
    
    document.getElementById('resultsModal').classList.remove('active');
    document.querySelector('.btn-control:first-of-type').innerText = 'Start Timer';
}

function submitQuiz() {
    if (answeredQuestions.size !== 100) {
        alert('Please answer all questions before submitting!');
        return;
    }
    
    clearInterval(timerInterval);
    timerRunning = false;
    
    const percentage = (score / 100) * 100;
    let performance = '';
    let performanceClass = '';
    let feedback = '';
    
    if (percentage >= 90) {
        performance = 'Excellent! 🌟';
        performanceClass = 'excellent';
        feedback = 'Outstanding performance! You have excellent knowledge of hematology.';
    } else if (percentage >= 80) {
        performance = 'Very Good! 👏';
        performanceClass = 'good';
        feedback = 'Great work! You have solid understanding of hematology concepts.';
    } else if (percentage >= 70) {
        performance = 'Good 👍';
        performanceClass = 'fair';
        feedback = 'Nice job! Review the concepts you found challenging for improvement.';
    } else if (percentage >= 60) {
        performance = 'Fair ⚠️';
        performanceClass = 'fair';
        feedback = 'You need to review several concepts. Focus on weak areas.';
    } else {
        performance = 'Needs Improvement 📚';
        performanceClass = 'poor';
        feedback = 'Study more and revisit fundamental hematology concepts.';
    }
    
    document.getElementById('finalScore').innerText = percentage.toFixed(1) + '%';
    const perfElement = document.getElementById('performanceText');
    perfElement.innerText = performance;
    perfElement.className = 'performance ' + performanceClass;
    document.getElementById('feedbackText').innerText = feedback;
    
    document.getElementById('resultsModal').classList.add('active');
}

function downloadResults() {
    const percentage = (score / 100) * 100;
    const minutes = Math.floor(timeElapsed / 60);
    const seconds = timeElapsed % 60;
    
    let content = `HEMATOLOGY QUIZ RESULTS\n`;
    content += `${'='.repeat(50)}\n\n`;
    content += `Date: ${new Date().toLocaleString()}\n`;
    content += `Score: ${score}/100 (${percentage.toFixed(1)}%)\n`;
    content += `Time: ${minutes}m ${seconds}s\n`;
    content += `Questions Answered: ${answeredQuestions.size}/100\n\n`;
    content += `${'='.repeat(50)}\n\n`;
    
    const element = document.createElement('a');
    element.setAttribute('href', 'data:text/plain;charset=utf-8,' + encodeURIComponent(content));
    element.setAttribute('download', `hematology-results-${Date.now()}.txt`);
    element.style.display = 'none';
    document.body.appendChild(element);
    element.click();
    document.body.removeChild(element);
}

window.onload = loadQuiz;
</script>

</body>
</html>
