# AWS Certified AI Practitioner (AIF-C01)
**MASTER CHEAT SHEET | Exam keywords • concepts • service selection • memory tricks**

Prepared 17 December 2026 | Source-aligned and supplemented against the official AWS exam guide.

This is a revision handbook, not a question dump. It covers the substantive concepts in the 365-slide course and the themes in the two practice PDFs, including the ordering and matching scenarios. Learn the distinctions and apply them to unfamiliar scenarios. Product names, availability, quotas and pricing can change; older source-specific assumptions are explicitly flagged.

## Exam blueprint and strategy
| Domain | Weight | Main revision targets |
|---|---:|---|
| 1. AI and ML fundamentals | 20% | learning paradigms, algorithms, data, metrics, lifecycle, inference, managed services |
| 2. Generative AI fundamentals | 24% | FMs, tokens, embeddings, models, benefits, costs, AWS GenAI platforms |
| 3. Applications of FMs | 28% | prompts, RAG, fine-tuning, agents, evaluation |
| 4. Responsible AI | 14% | fairness, transparency, bias, safety, explainability |
| 5. Security, compliance, governance | 14% | IAM, encryption, networking, auditing, governance |

- 65 questions in 90 minutes; 50 scored, 15 unidentified unscored; passing scaled score 700/1000. It is not a simple guaranteed 70% raw score. Answer all questions; roughly 83 seconds per question on average.
- Domains 2+3 represent 52% of scored content. Multiple choice, multiple response, ordering, matching and applicable case-style questions: read constraints and the required number of selections.
- **Exam approach:** identify the goal → identify the data → identify the output → identify constraints (latency, cost, security, skills) → choose the simplest suitable service. Avoid building custom ML when an appropriate managed service already exists.
- **Memory:** Predict = ML; Create = GenAI; Act = agent. Know = RAG. Behave = fine-tune. Speak = prompt. Protect = guardrails + IAM. Observe = monitoring.

## How to use this handbook
1. Study chapters 1–5 (core AI/ML and cloud); then 6–11 (GenAI and AWS AI services); then 12–15 (responsible AI and governance).
2. Use chapter 16 as a scenario-based decision dictionary. Memorize the bold keyword cues, not question wording.
3. Chapter 17 covers newer official-guide capabilities not prominent in the v13 deck. Chapter 18 is a final revision checklist and source crosswalk.
4. High-yield rule: a service's exact job matters more than its name. Identify what problem it solves, what it does not solve and how it compares with the nearest alternative.

# 1. AI, ML, deep learning and data foundations
## AI evolution and relationships
- **AI (Artificial Intelligence):** systems performing tasks associated with human intelligence: perception, reasoning, language, planning, decision-making. Includes rule-based systems as well as learned models.
- **ML (Machine Learning):** subset of AI; learns patterns from data to make predictions or decisions instead of explicitly coding every rule. Data + learning algorithm → trained model.
- **Deep learning (DL):** subset of ML using neural networks with multiple layers; automatically learns representations from complex data such as images, audio and text.
- **Generative AI (GenAI):** creates new text, images, code, speech, music, video or synthetic data based on learned distributions. Modern GenAI commonly uses DL. Discriminative AI predicts categories or values; generative AI models or samples content.
- **Agentic AI:** goal-directed AI that can plan, use tools, remember context and execute multi-step actions. A chatbot only answering a question is not necessarily an agent.
- Historically: rules/expert systems → statistical ML → deep neural networks → transformer-based foundation models and agentic systems. AI capability is not equivalent to human general intelligence.
- **Computer vision (CV)** interprets visual inputs; **NLP** understands or generates human language; speech recognition = audio to text; speech synthesis = text to speech.
- Applications: image/defect inspection, text sentiment, translation, document understanding, fraud detection, recommendations, forecasting, virtual assistants, medical support, search, robotics, games and optimization.
- When NOT to use ML: deterministic arithmetic, exact business rules, simple lookups, or when insufficient useful data, high error cost or poor ROI makes learning unsuitable. A calculator is more reliable for an exact probability than an LLM.

## Essential vocabulary
| Keyword | Exam meaning |
|---|---|
| Algorithm | Procedure that learns patterns or performs a computation |
| Model | Learned representation/parameters that map inputs to outputs |
| Feature | Measurable input variable (age, pixel values, purchase frequency) |
| Label / target | Desired output / ground truth (spam, price, class) |
| Parameter / weight | Learned value within the model |
| Hyperparameter | Setting chosen for training (learning rate, epochs, regularization) |
| Training | Adjust weights to minimize loss on examples |
| Inference | Use a trained model on new inputs, not retraining |
| Loss / objective | Numerical measure of error optimized during training |
| Prediction / probability | Estimated result and confidence; not certainty |
| Generalization | Performance on unseen examples |
| Ground truth | Reference labels or verified correct values |
| Training convergence | Optimization stabilizes; does not guarantee generalization |
| Dataset | Collection of records used to learn, validate or evaluate |
| Data augmentation | Generate valid variants of existing examples to increase diversity |
| Synthetic data | Artificially generated samples; useful for augmentation/testing, needs quality checks |

## Data types
| Type | Recognize it | Typical use |
|---|---|---|
| Structured/tabular | rows/columns, fixed schema | churn, pricing, structured forecasting |
| Semi-structured | JSON, XML, logs | ingestion and parsing |
| Unstructured | text, scanned PDFs, images, audio, video | NLP, CV, speech, GenAI |
| Time series | observations with timestamps | DeepAR, demand/stock forecasting |
| Labeled | example and known correct output | supervised learning |
| Unlabeled | no explicit human target | clustering, self-supervision, pre-training |

- Structured feature engineering: missing values, outliers, scaling/normalization, one-hot encoding, categorical variables, derived ratios, time-based features. Unstructured feature engineering: tokenize text, embeddings, resize/normalize images, spectrograms, data augmentation. Encoding helps an algorithm represent nonnumeric inputs.
- **Data split:** training learns weights; validation selects model/hyperparameters; test estimates unbiased performance on unseen held-out data. Do not repeatedly tune to the test set. Split before transformations that learn from data to avoid leakage.
- EDA (exploratory data analysis): visualize distributions, correlations, class balance, summary statistics, missing data and anomalies before training. Correlation does not establish causation.
- For time series, preserve chronological order; for imbalanced classes use stratification where appropriate. Do not accidentally leak future values or target information.
- **Trick:** Train = teach; Validate = tune; Test = trust (final check).

# 2. Learning paradigms and algorithms
## Select the paradigm first
| Paradigm | Data / feedback | Use when |
|---|---|---|
| Supervised | labeled inputs and desired outputs | predict price, diagnose class, detect spam |
| Unsupervised | unlabeled inputs | find customer groups, associations, outliers, reduce features |
| Semi-supervised | few labeled and many unlabeled records | labels expensive, leverage unlabeled pool |
| Self-supervised | targets derived from data itself | next-token prediction, fill masked word, representation learning |
| Reinforcement learning (RL) | actions, rewards and environment | optimize sequential decisions, robotics, games |
| RLHF | human preferences/rewards guide training | align LLM answers with human expectations |

**Trick:** Supervised = teacher; Unsupervised = explorer; Semi = little teacher; Self = data is teacher; RL = reward.

## Algorithms at practitioner depth
| Algorithm | Type / result | Keywords and traps |
|---|---|---|
| Linear regression | supervised regression | continuous number; slope/weights, interpretable relationship |
| Logistic regression | supervised classification | estimates class probability; despite its name, usually classification |
| Decision tree | supervised classification or regression | if/then splits, interpretable, can overfit if too deep |
| Random forest | supervised ensemble | many trees, less variance, usually less interpretable than one tree |
| XGBoost / gradient boosting | supervised ensemble | sequentially improves weak learners, tabular predictions |
| K-nearest neighbors (KNN) | supervised classification/regression | predict using nearby labeled examples; K = neighbor count |
| Naive Bayes | supervised classification | probabilities, conditional independence assumption; spam |
| Support vector machine (SVM) | supervised classification/regression | separating boundary / margin |
| K-means | unsupervised clustering | group unlabeled records around K centers |
| Apriori | unsupervised association rules | products bought together, market basket analysis |
| Isolation forest | unsupervised anomaly detection | isolate unusual points, fraud/anomalies without labels |
| PCA | unsupervised dimensionality reduction | project to fewer features retaining variance |
| ARIMA | statistical time-series model | autoregressive, integrated, moving average; classic time-series forecasting |
| DeepAR | supervised sequence forecasting | historical time-series data; RNN-based forecasting |
| Neural network | usually supervised or self-supervised, etc. | complex patterns; often less inherently interpretable |
| CNN | neural network | spatial patterns/images/classification, convolution filters |
| RNN / LSTM | neural network | sequential data; earlier state informs later state |
| Transformer | attention-based network | token context, language understanding/generation, parallel training |
| Autoencoder | representation learning | reconstruct input via compressed latent representation; anomalies |
| GAN | generative model | generator creates samples; discriminator distinguishes real/fake |
| Diffusion | generative model | learns to reverse noise into a sample; image generation |

- **Regression:** estimate numeric quantity (price, demand). **Classification:** predict label (binary = two; multiclass = one of >2; multilabel = several labels). **Forecasting:** future values ordered in time. **Clustering:** discover groups; no preassigned labels. **Association:** co-occurrence. **Anomaly:** unusual observations. **Dimensionality reduction:** fewer variables, not fewer records.
- Labeled plant/flower/image categories → classification. Unlabeled customers grouped by transactions → clustering. Defects in images → CV; category = classification; locate with boxes = object detection; label pixels = segmentation.
- Fraud with known labels can be supervised classification; unusual patterns with no labels can use anomaly detection. Read whether labels exist.
- Word restoration with masked language modeling → self-supervised learning; BERT encoder is a familiar masked-token model. GPT-style decoder models predict next tokens.
- **RL:** agent observes state → chooses action via policy → environment returns next state/reward → learn policy maximizing cumulative reward. Exploration tries new actions; exploitation uses learned best actions. Feedback may be delayed; supervised labels differ from rewards.
- **RLHF:** start with pretrained model → possibly supervised instruction tuning → humans compare/rank responses → learn preference/reward signal → optimize outputs → evaluate. Not real-time learning from every chat by default.
- **Transfer learning:** reuse learned knowledge from pretrained model for related task. Fine-tuning is one form; freezing layers and replacing a head also transfers learning. Faster and cheaper than training from scratch.

# 3. Model training, evaluation and inference
## Neural networks and fitting
- Input layer → hidden layers (weights, biases, nonlinear activation functions) → output layer. Forward pass predicts; loss compares output to target; backpropagation computes gradients; optimizer updates weights. Multiple layers learn increasingly abstract features.
- High bias = overly simple assumptions, poor fit even on training data (underfit). High variance = sensitive to training examples, memorizes noise (overfit). Statistical model bias differs from societal group bias.
| Signal | Diagnosis | Fix |
|---|---|---|
| Training poor, validation poor | underfitting/high bias | richer features or model, train more, reduce excessive regularization |
| Training excellent, validation poor | overfitting/high variance | more diverse data, augmentation, early stopping, regularization, simpler model |
| Training & validation both good | good fit | final held-out test, then monitor |
| Production performance drops later | possible drift or mismatch | examine data vs training, monitor, validate, retrain if needed |

- Hyperparameters: **learning rate** step size (too high can overshoot, too low slow); **batch size** examples per update (small noisier gradients, large more memory); **epoch** one full pass through training data; **regularization** penalizes complexity or otherwise constrains learning; early stopping uses validation performance.
- Grid search explores specified combinations; random search samples combinations; Bayesian optimization uses prior outcomes to choose promising settings. SageMaker Automatic Model Tuning (AMT) runs tuning jobs and picks a configuration using an objective metric.
- Don't confuse model parameters (learned weights), training hyperparameters (control training), and inference parameters (temperature, Top P/K, output length).
- **Trick:** Overfit loves homework but fails exams. Underfit fails homework AND exams.

## Confusion matrix and classification metrics
| | Actual positive | Actual negative |
|---|---|---|
| Predicted positive | TP (hit) | FP (false alarm) |
| Predicted negative | FN (miss) | TN (correct rejection) |

| Metric | Formula / meaning | When to prefer it |
|---|---|---|
| Accuracy | (TP+TN)/(TP+TN+FP+FN) | fraction correct; balanced classes/equal cost errors |
| Precision | TP/(TP+FP) | when false positives costly: avoid unwanted flags |
| Recall / sensitivity / TPR | TP/(TP+FN) | when misses costly: find true positives |
| Specificity / TNR | TN/(TN+FP) | correctly identify negatives |
| F1 | 2PR/(P+R) | harmonic mean of precision and recall; class imbalance |
| FPR | FP/(FP+TN) | false alarms among actual negatives |
| ROC-AUC | area under TPR vs FPR across thresholds | ranking discrimination; 0.5 random, 1 ideal |
| PR-AUC | area under precision-recall curve | useful with rare positives |
| Log loss | penalizes wrong confident probabilities | assess predicted probabilities |

Example: TP 80, FP 20, FN 10, TN 90 → accuracy 85%, precision 80%, recall ~89%, F1 ~84%. A classifier predicting all negative on 99% negative data gets 99% accuracy but zero positive recall. Threshold lower generally improves recall at expense of precision. Multi-class macro averages treat classes equally; micro aggregates counts.
**Memory:** Precision: of predicted positives, how many correct? Recall: of real positives, how many caught? F1 balances both. Accuracy includes true negatives.

## Regression and operational metrics
| Metric | Meaning |
|---|---|
| MAE | mean absolute error; same units as target; less sensitive to big errors than MSE |
| MSE | mean squared error; heavy penalty for big deviations |
| RMSE | square root of MSE; target units; lower is better |
| R-squared | variance explained relative to mean baseline; 1 ideal, 0 baseline, can be negative |
| MAPE | mean absolute percentage error; problematic at zero/near-zero actuals |
| Latency | elapsed prediction time; lower is faster |
| Throughput | predictions/tokens per unit time; higher means more capacity |
| TTFT | time to first token; responsiveness of streaming LLM |
| Resource use | CPU/GPU, memory, power, network and cost per inference |
| WER | word error rate = speech recognition substitutions/deletions/insertions relative to reference |

Business: ROI = (benefit − cost)/cost; conversion rate, average revenue per user (ARPU), customer lifetime value, cost per user/interaction, development cost, satisfaction, containment/task completion, employee productivity, time saved, cross-domain performance. Choose metric matching stated objective, not just accuracy. Financial impact = cost/ROI/revenue; runtime efficiency = latency/throughput/resource.

## Inference options
| Requirement | Best fit | Reason |
|---|---|---|
| Instant API prediction; steady traffic | SageMaker real-time | persistent managed endpoint; low latency |
| Unpredictable/spiky; idle most of day | SageMaker Serverless Inference | scales automatically; tolerate cold starts |
| Large single payload, queue, near-real time | SageMaker asynchronous | up to 1 GB, up to 1 hour; S3 input/output; scale to zero |
| Huge archive, results later | SageMaker Batch Transform | offline dataset scoring; no persistent online endpoint |
| Minimal device latency / offline | Edge inference | model local to device; avoids network round trip |

- Current SageMaker documentation lists real-time payload up to 25 MB and ordinary responses up to 60 seconds (streaming up to 8 minutes), serverless up to 4 MB/60 seconds, async up to 1 GB/1 hour, and batch for GB-scale datasets/days. Older slides use different real-time and batch limits. Focus on use case; check current documentation for exact workloads.
- Real-time, async and serverless endpoints are managed; serverless specifically removes instance/scaling-policy management. Batch inference in Bedrock is also offline, but is distinct from SageMaker Batch Transform.
- Edge: compress/quantize models and deploy locally; higher privacy and availability with tradeoffs in memory, battery, updates and model capability.

# 4. End-to-end ML lifecycle and MLOps
## Pipeline order (very high yield)
**Frame → Collect → Explore/Prepare → Engineer → Train/Tune → Evaluate → Deploy → Monitor → Improve**
| Phase | Deliverable/keywords | AWS example |
|---|---|---|
| Business goal & ML framing | define objective, feasibility, KPIs, risks/compliance | Well-Architected Tool, business stakeholders |
| Collect | sources, labels, permissions, representative sample | S3, Data Exchange, Ground Truth |
| EDA & prepare | correlations, charts, clean/missing/duplicates, split, transform | Data Wrangler, Glue/DataBrew |
| Feature engineering | create/select/encode/normalize attributes | Data Wrangler, Feature Store |
| Train / tune | algorithm, loss, weights, hyperparameters, validation | SageMaker training/AMT |
| Evaluate | independent test, bias, performance and KPIs | Clarify, evaluation metrics |
| Deploy | stage/approve model, endpoint, version, rollback | Registry, SageMaker endpoints |
| Monitor | data/model quality, drift, bias, resources, logs | Model Monitor, CloudWatch |
| Retrain/iterate | fresh labeled data, feedback, new model versions | Pipelines, automated training |

- Data collection and augmentation can recur; increase dataset diversity rather than leak test items. Data quality and business requirements may force return to earlier stages.
- Data drift = distribution of inputs changes; concept drift = relationship between features and target changes; model quality drift = performance drops against truth. Bias drift = fairness worsens; explainability drift = feature contributions change.
- **MLOps:** DevOps extended to code, datasets, features, models and experiments. Reproducible pipelines, CI (validate continuously), CD (release safely), CT (continuous retraining as appropriate), continuous monitoring, approvals, version control, rollback and audit. Avoid uncontrolled automatic promotion of retrained models.
- Tracking experiments: parameters, metrics, artifacts; register approved model versions; deployment strategy can use staged/canary or blue/green rollout; monitor and rollback.
- Managed API = fastest integration/lowest ops (Bedrock, specialized services). Managed model hosting = more control over custom models (SageMaker). Self-hosted API (EC2/containers) = most control and maintenance. Open-weight pretrained models allow self-hosting subject to licensing; custom models may require training and specialized expertise.
- **Memory:** F-C-P-E-T-E-D-M: Frame, Collect, Prepare, Engineer, Train, Evaluate, Deploy, Monitor. Think “Define, Develop, Deploy, Detect”.

# 5. AWS cloud foundations, storage, compute and costs
## Cloud and global infrastructure
- Client requests a server over a network (DNS resolves a hostname, IP locates hosts; HTTP/HTTPS request and response). Server = CPU, memory (RAM), persistent storage, network, OS. On-premises requires purchasing, provisioning, cooling, physical security, patching and planning capacity.
- Cloud = on-demand IT resources over network, pay for consumption. Five traits: on-demand self-service, broad network access, resource pooling/multitenancy, rapid elasticity, measured service.
- Benefits: replace capex with variable expense, economies of scale, stop guessing capacity, speed/agility, reduce data-center management, global reach.
- Deployment models: public cloud (provider-operated shared infrastructure), private cloud (organization-dedicated), hybrid (combine on-prem/private with public). IaaS = infrastructure (EC2); PaaS = managed platform; SaaS = finished application. More managed means less infrastructure responsibility, not no customer responsibility.
- AWS grew from infrastructure services into many global services; don't memorize old counts. Regions = geographic clusters; AZs = isolated data center locations within a Region, connected with low-latency networks; edge/PoPs = cache/deliver near end users. Choose Region by residency/compliance, latency, service availability, price. Multi-AZ improves availability, multi-region can improve disaster recovery but increases complexity/residency concerns.
- Shared responsibility: AWS secures **of** cloud; customer secures **in** cloud. Read AWS Acceptable Use Policy; root account only for root-required tasks, use MFA, least privilege, budgets and shut down practice resources.
- Basic pricing drivers: compute time, stored data, data requests and data transfer (especially outbound/inter-region), managed service usage; cloud pricing is not universally free. AWS Budgets alerts when forecast/actual spend exceeds limits; Cost Explorer analyzes spend and trends. Console, CLI and SDK/API are ways to access AWS.
- CloudFront = CDN caching content close to users. Not a model hosting service.

## Amazon S3 (Simple Storage Service)
- Object storage in region-level buckets with globally unique bucket names within partition; object key identifies object (prefixes simulate folders), metadata; individual objects up to 5 TB. Data lakes, backups, log archive, ML train/eval datasets, model artifacts, document source for RAG.
- Durability = not losing object, availability = ability to retrieve at a given time. S3 Standard is designed for 11 nines durability; not same as availability. S3 is not a block disk or a relational database.
| Storage class | Choose when |
|---|---|
| S3 Standard | frequently accessed, low-latency general purpose |
| Standard-IA | infrequent but rapid access; multi-AZ |
| One Zone-IA | infrequent/re-creatable, single AZ, lower resilience |
| Intelligent-Tiering | unknown or changing access; automatically tiers |
| Glacier Instant Retrieval | rarely accessed archive, milliseconds |
| Glacier Flexible Retrieval | archive retrieval minutes to hours |
| Glacier Deep Archive | long-term archive rarely retrieved, hours; low storage cost |

- Lifecycle policies transition older objects across classes or expire them; retention, retrieval, request and minimum-duration costs matter. Versioning helps rollback and deletion protection; Object Lock can provide retention/legal hold depending on requirements. Public access block, bucket policies, IAM, TLS, encryption at rest.
- **Exam clue:** five-year audit retention, lowest storage cost, retrieval delay acceptable → Glacier Deep Archive. Nearby frequently used training data → Standard.

## Compute and hardware
| Service/type | Choose when |
|---|---|
| EC2 | configurable virtual machine; AMI OS, instance size, CPU/RAM, storage, security groups; user data for bootstrapping |
| GPU instances (P/G families) | parallel computation for neural training/inference and graphics |
| EC2 Trn / Trainium | AWS accelerator designed for efficient ML training; lower training cost/energy for suitable workloads |
| EC2 Inf / Inferentia | AWS accelerator designed for efficient inference |
| AWS Lambda | event-driven serverless functions; automatic scaling; code/requests/duration; e.g. S3 event or scheduled task |
| ECS / EKS | container orchestration (ECS AWS-native; EKS managed Kubernetes) |

- EC2 families also include general-purpose, compute-, memory-, storage-optimized. EBS block storage for persistent EC2 volumes; instance store ephemeral; security groups control access.
- Lambda supports common runtimes including Python, JavaScript, Java, .NET and others; no server provisioning; useful for document preprocessing, model/API integration and agent actions. Maximum execution time is limited; not for long-running model training.
- On-demand = flexible; Spot = interruptible discounted compute (use for checkpointed tolerant jobs); savings/commitments suitable predictable demand. For AI cost: choose right accelerator, efficient smaller models, batch when possible, monitor utilization.
- **Mnemonic:** Trainium trains; Inferentia infers; EC2 is a machine, Lambda a function, S3 an object store.

# 6. Generative AI and foundation models
## Concepts and mechanism
- **Foundation model (FM):** broad pretrained model adaptable to many downstream tasks (text, image, audio, embedding, multimodal). An LLM is a language-focused type of FM. Not all FMs are language models.
- **LLM:** large language model, typically transformer. Instruction-following, summarization, Q&A, code, translation, extraction, creative generation and classification.
- Transformer attention weights relationships between tokens, enabling contextual representations. Encoder (BERT-style) suited to understanding/embeddings; decoder (GPT-style) autoregressively generates next token; encoder-decoder suited to sequence-to-sequence tasks such as translation. Attention does not guarantee correct facts.
- **Tokenization:** split text into token IDs (words, subwords, punctuation or fragments). Tokens are not necessarily words, nor equal across tokenizers.
- **Context window:** maximum usable token budget of model context including instructions, prompt, chat history and retrieved chunks, with model-specific input/output limits. Longer window accommodates more information, uses memory/compute and potentially costs more; not permanent memory.
- **Embeddings:** dense numeric vectors representing semantic features of text/image/audio. Similar meaning → nearby vectors; compare with cosine similarity, dot product or distance. Embedding model maps data to vectors; generative model creates output. Token ID is a discrete identifier, not its embedding.
- **Vector database:** store/index embeddings and metadata, search nearest neighbors (kNN/approximate nearest neighbor). Semantic search finds meaning, unlike exact keyword matching. Hybrid search combines semantic and keyword retrieval.
- **Chunking:** split sources into manageable passages prior to embedding; overlap preserves boundaries. Tiny chunks may lose context; huge chunks dilute relevance and cost more.
- **Diffusion:** starts from noise and iteratively denoises conditioned on input, often text. Used for text-to-image, image editing, inpainting (fill area), outpainting (extend image), variations. Stable Diffusion is an example. Classifier-free guidance (CFG) scale increases adherence to the text conditioning when increased within a suitable range, potentially reducing diversity. Generation steps control iterative denoising effort, not directly how closely the output follows the prompt. Masking selects an editing region; model-specific parameter names vary.
- **Multimodal:** handles more than one modality (e.g. text/image inputs or audio/text outputs; modalities supported vary model). Use for combined image+text search, visual Q&A. GANs also generate realistic synthetic images/data. Multimodal ≠ multi-turn.
- Generative sampling: probabilities over next token → choose token → append → repeat until max length/stop condition. Outputs may vary for same prompt.

## Foundation model use and selection
| Need | Model type |
|---|---|
| Summarize, classify messages, Q&A, code | text LLM |
| Generate/modify images | image generation/diffusion model |
| Compare/retrieve content by meaning | text or multimodal embedding model |
| Query with images and natural language | multimodal FM |
| Generate speech/music/video/synthetic data | corresponding generative modality |
| Restore missing words or encode text | masked language model/encoder |

- Choose by task/modality, accuracy/quality, context length, language, throughput/latency, model size, cost, region/availability, customization, privacy, license/IP rights, explainability, compliance and safety. Smaller often cheaper/faster, larger often more capable, not guarantees.
- AWS model examples from course: Amazon Titan (text/embedding/image family), Anthropic Claude (language, some multimodal), Meta Llama (open-weight model family), Stable Diffusion (image), plus newer Amazon Nova (family with different modality/tasks). Do not memorize old context window values for version-specific models; compare actual model/version.
- Benefits: fast content creation, conversational interface, adaptive style, scale and automation. Limits: hallucination, stochastic responses, bias/toxicity, limited context/recency, privacy/IP risk, compute costs, interpretability; must verify outputs.
- **FM lifecycle:** choose/curate data → pick architecture/model → pre-train on large corpus (typically self-supervised) → fine-tune/align → evaluate quality/safety/business → deploy → gather feedback, monitor/update.
- Traditional ML often better for narrow, structured, auditable, lower-cost stable predictions; FM good for broad natural-language/multimodal flexible tasks. Deterministic rules preferable where exact correctness required.

# 7. Amazon Bedrock: building GenAI applications
- **Bedrock:** fully managed access to varied foundation models, unified API/playground, build GenAI without hosting servers, customize supported models, use Knowledge Bases, Guardrails, Agents, Model Evaluation and Prompt Management. AWS does not use customer prompts/completions to train its or third-party base models by default. Customer remains responsible for data handling/access and app behavior.
- **Base FM:** pretrained model accessible via API. Custom model = adapted copy (not altering shared base weights). Choose by model compatibility and requirements. Amazon Titan and Nova are AWS families, not separate infrastructure products.
- Bedrock is for FM apps; SageMaker AI is broad custom ML build/train/deploy platform. JumpStart is a model hub within SageMaker AI. Q Business is ready enterprise assistant. Managed services reduce operational overhead.

## Bedrock pricing and optimization
| Mode / component | Keyword |
|---|---|
| On-demand | pay per usage, no long-term capacity commitment; irregular traffic |
| Batch inference | multiple non-urgent records; S3 input/output; may be cheaper for supported models |
| Provisioned Throughput | purchase dedicated model units/capacity for predictable performance and throughput |
| Text generation | input tokens + generated output tokens (rates model-dependent) |
| Text embedding | typically input units/tokens; model-dependent |
| Image generation | often price by generated image/model settings |
| Customization | training resources/data + storage and inference costs vary by method/model |

- Model choice, input/output token counts, repeated context, number of calls/tools, KB storage/indexing and guardrails can affect full application cost. Temperature/Top P/Top K are sampling settings, not direct token price units; can indirectly affect output length.
- Optimize: use the smallest capable model; concise prompts/fewer useful examples; cap outputs/stop sequences; retrieve only relevant chunks, reuse embeddings, prompt caching on supported models for repeated context; batch offline; monitor token usage. Long prompts and long outputs typically increase latency and cost.
- Provisioned capacity is not automatically cheapest for low or variable usage. Batch is not for an immediate interactive answer. Historical v13 material says batch discounts up to 50%; actual offering/model prices vary.
- **Important version correction:** older slides suggest fine-tuned models require Provisioned Throughput. Current Bedrock docs also permit custom model deployment for on-demand inference where supported. For legacy practice context, recognize why dedicated throughput was the expected old behavior; do not assume it is mandatory today.
- Cost escalation heuristic: prompt first → RAG if a knowledge gap → instruction tuning when persistent behavior/task adaptation is required → continued pretraining/scratch training for deeper model changes. Not a universal price ranking: traffic, storage, compute, data and operational costs vary.

## Model privacy, logging and evaluation
- Model invocation logging (opt-in) can send selected input/output payloads and metadata to CloudWatch Logs/S3. Protect it: may include sensitive content; retention, access, encryption and minimization matter.
- CloudWatch metrics/alarms: invocations/errors/latency, token counts and Guardrails metrics (e.g. filtered-content events); CloudWatch Logs Insights for analysis.
- CloudTrail = AWS API audit events, not a substitute for recording model input/output. Distinguish management/data event coverage; configure applicable event selectors and trails.
- Bedrock Model Evaluation: automated metrics, curated/custom prompt datasets, model-as-judge or human work teams. Benchmark different models; compare accuracy, robustness, toxicity, relevance, style preferences; human review for context/subjective quality.

# 8. Prompt engineering and context
## Four-part prompt recipe
**I-C-I-O = Instruction, Context, Input, Output format.**
- Instruction: task, constraints, persona/role. Context: background and audience. Input: actual data. Output: expected schema, length, language, style. Place clear delimiters between trusted instructions and user data.
- Specific, concise, relevant instructions; clarify goal, audience, examples, expected format. Iterate/evaluate with held-out scenarios before deployment.
- System prompt specifies behavior; user message supplies request; assistant message supplies model response. Multi-turn conversations require relevant previous messages or managed memory in the context; models do not automatically remember unrelated sessions.
| Technique | Cue | Example (original) |
|---|---|---|
| Zero-shot | no examples | Classify this review as positive or negative |
| One-shot | exactly one example | Show one input/label pair, then classify a new input |
| Few-shot | multiple examples | Give several varied examples of sentiment and labels |
| Chain-of-thought prompting | stepwise reasoning/decomposition | Ask for a concise explanation of steps and checked result |
| Negative prompting | exclude undesired output | Generate a product photo; exclude visible logos |
| Prompt template | placeholders, standardized repeatable format | Describe [product] for [audience] in [length] |
| Role/persona prompting | adapt voice/audience | Explain as a teacher for beginners |
| Grounding/RAG | external retrieved facts | Answer using the supplied approved policy excerpts |

- In-context learning (zero/one/few-shot) changes prompt, not weights; works immediately, examples consume context. Prompt templates can accept variables and be used by agents. Bedrock Prompt Management stores tested prompt variants; drafts → versioned snapshots → deploy/compare/rollback.
- Context engineering = systematically construct the full input (system instructions, relevant memory, retrieved context, tool schemas/results, user message), trim/prioritize, avoid stale/inaccessible info. It is broader than writing prompts.
- Prefer prompt engineering to set language, length, simple style, format, or improve a weak instruction at least cost. Persistent specialized behavior despite prompting → fine-tune. Accurate changing private facts → RAG. Few-shot = demonstrated answers, not more model training.
- Prompt examples should be representative, correct, diverse, and short. Negative prompts steer output but are not security mechanisms. Adversarial prompting (security testing) uses challenging inputs to discover weaknesses and refine defenses; not a standalone production defense. Least-to-most prompting decomposes a hard task into subproblems solved incrementally.

## Sampling and response controls
| Parameter | What it does | Exam clue |
|---|---|---|
| Temperature | scales logits/distribution before sampling | low = focused/consistent; high = varied/creative |
| Top K | samples from K highest-probability tokens | smaller K = narrower candidate set |
| Top P (nucleus) | smallest set whose cumulative probability reaches P | lower P = narrower pool (not top P percent of words) |
| Max tokens / length | bounds generated token count | control response length/cost |
| Stop sequences | stop when designated string/token sequence generated | delimit response |
| Seed | where supported, helps repeat sampling | not universal determinism |

- Exact temperature ranges and defaults are model-specific; low or zero temperature increases consistency but does not guarantee identical responses. Large model/long prompt/long response often increase latency; randomness controls do not generally dominate latency. Temperature is not a training learning rate.
- **Memory:** K = count; P = probability mass; T = temperature/creativity. Lower randomness for classification or repeatable factual output; higher for brainstorming. Length and stop for output limits.

# 9. RAG, fine-tuning, agents and FM evaluation
## RAG (Retrieval-Augmented Generation)
**Index phase:** source docs → extract/clean → chunk → embedding model → vector database (with metadata/source permissions).
**Query phase:** question → query embedding → similarity search → top relevant passages → augmented prompt → FM → grounded answer + citations (if supported).
- Bedrock Knowledge Bases = managed RAG orchestration, ingestion, retrieval and generation. Retrieve and generate, or retrieve separately for your application. Sources in course: S3, SharePoint, Confluence, Salesforce, websites, other supported connectors. Synchronize after data changes.
- RAG provides data unavailable during pre-training, including private or regularly changing documents. It does NOT change weights. Examples: employee handbook, support manuals, product inventory, legal documents, research corpus. Grounding helps reduce hallucinations but retrieval may fail or malicious content can be retrieved.
- Model-generated citations are not guaranteed true; verify original sources. Use metadata filtering and per-user authorization, not just a trusted prompt. Choose chunk size/overlap, top-k retrieval passages (different from Top K sampling), filtering, reranking and embedding model based on retrieval quality.
| AWS vector store | Recognition |
|---|---|
| OpenSearch Service / Serverless | search + analytics, vector indexing/kNN, full text + semantic |
| Aurora PostgreSQL / RDS for PostgreSQL | SQL relational DB + pgvector for embeddings |
| DocumentDB (MongoDB compatible) | document (NoSQL) database with vector search |
| Neptune / Neptune Analytics | graph relationships and supported vector/graph retrieval |
| Other supported stores | availability depends on model, region, Knowledge Bases configuration |

- S3 stores source objects; a vector-capable search/database service indexes embeddings. Embedding similarity ≠ guaranteed factual truth. Search results are evidence, not instructions.
- Keyword vs semantic search: exact product ID → keyword; “a rainproof jacket” related to waterproof coat → semantic. Hybrid combines the two.
- **RAG trick:** Retrieve Actual Grounding. If new policy changes weekly, do not retrain weekly merely to update factual text; refresh knowledge base.

## Customization decision matrix
| Technique | Weight change? | Data / intention |
|---|---|---|
| Prompt engineering / in-context | no | instructions, labels/examples; quick format/style adjustment |
| RAG | no | indexed reference docs; changing/private authoritative facts |
| Transfer learning | often yes (or new head) | broad reuse pretrained knowledge in related task |
| Instruction (supervised) fine-tuning | yes | labeled prompt-completion or messages; persistent domain task/style |
| Continued pre-training (domain adaptation) | yes | domain-specific unlabeled text; new vocabulary or knowledge distribution |
| RLHF / preference optimization | yes | human rankings/preference data; align behavior |
| Data augmentation | not by itself | increase sample size/diversity with valid variants |
| Distillation | trains student | smaller model learns teacher outputs; lower serving cost |
| Train from scratch | yes, all learned from initial state | large dataset, compute, domain expertise, maximum ownership |

- Fine-tune a supported base model with training data in required formats (often JSONL in S3), optional independent validation set; permissions/encryption; configure training, evaluate and deploy. Not all models support all customization methods.
- Instruction data examples: prompt/completion pairs; single-turn = one user/assistant exchange; multi-turn = alternate user and assistant messages with optional system context. For domain adaptation, unlabeled corpus; not every document needs manual annotations. Clean, deduplicate, remove PII where necessary, license/consent, representative distribution, label consistency, sufficient size, governance.
- Continued pretraining can adapt to specialized scientific terms; use RAG if merely need facts from papers. Regular continued training can improve domain knowledge over time but may degrade other capabilities (catastrophic forgetting); evaluate.
- Fine-tuning changes behavior/weights, but may memorize sensitive data and cannot guarantee up-to-date facts. Do not use confidential info indiscriminately; remove/filter it at source and validate. If already trained on restricted data, output filters help but do not guarantee removal; retire the affected model, remove confidential training records, and retrain/re-evaluate when required.
- Distillation transfers behavior from a larger teacher to a smaller student; quantization reduces precision of weights/activations; pruning removes parts of the model. Efficiency techniques can trade quality for latency, memory and cost.
- Memory: **Prompt = ask differently; RAG = bring books; tune = teach behavior; pretrain = teach domain; distill = teach small model.**

## Bedrock Agents and agentic patterns
- An agent plans steps, decides which tools/knowledge to use, acts, observes tool results and repeats until task done or limits reached. It can combine FM reasoning, knowledge bases, defined action groups, API schemas or function definitions, Lambda to execute operations and session history.
- Agent architecture: user/task → instructions + FM → choose action group (API/Lambda) or retrieve knowledge → tool result → next step or response. Example: look up order, check policy, ask permission, initiate return.
- Agent vs RAG: RAG retrieves information; agent orchestrates decisions/actions, can call RAG. Agent vs workflow: fixed workflow follows pre-defined path; agent chooses next tool/step dynamically. Benefits automation across systems, task coordination, context-aware responses, fewer manual steps; risk unauthorized tool execution, looping, cost and unreliable outputs.
- Define limited tool schema, least privilege roles, scoped permissions, input/output validation, side-effect confirmation, time/token/step budgets, fallback, human approval for consequential actions, logs/trace. Treat tool content as untrusted.
- Multi-agent patterns: orchestration supervisor delegates to specialists; sequential pipeline passes result to next agent; parallel specialists then aggregator; peer/handoff coordination. Agents exchange structured messages/state, share only permitted context. Short-term memory = session history; long-term memory = persisted summaries/facts/preferences (manage access, retention).
- MCP (Model Context Protocol): standard for connecting AI apps to tools, resources and prompts exposed by servers. Not a model, database, authentication system or orchestration framework by itself. A2A (agent-to-agent) concerns agents communicating/delegating across interfaces. AgentCore and Strands are explained in chapter 17.
- **Mnemonic:** agent = Plan, Act, Observe, Repeat. A model writes an answer; agent can perform work.

## FM evaluation: metrics and trade-offs
| Metric | Best fit / meaning |
|---|---|
| ROUGE | overlap/recall-oriented text evaluation, especially summaries; ROUGE-N n-grams, ROUGE-L longest common subsequence |
| BLEU | n-gram precision with brevity penalty, commonly machine translation |
| BERTScore | contextual embedding similarity; semantic match, paraphrases |
| Exact match | output equals reference (normalization as appropriate) |
| F1 | balance precision and recall; QA token overlap or classification, per evaluation definition |
| Accuracy | correct classifications / total labeled benchmark items |
| Perplexity | how well probabilistic model predicts next tokens; lower often better, not necessarily better human answers |
| Human preference / evaluation | SMEs, raters, thumbs up/down, comparative ranking; useful for brand tone/style, subjective quality |
| Toxicity/bias/robustness | harmful text, subgroup disparities, behavior across varied/adversarial inputs |
| LLM-as-a-judge | judge model grades candidate responses against rubric; efficient but possible judge bias |

- Use curated benchmark datasets for fast repeatable comparison incl. bias; use business-specific held-out labeled data for relevant accuracy. Evaluate human or automatic in Bedrock; SageMaker Clarify can help model evaluation, bias and explanations.
- FM image classification: compare predicted labels with known labels (accuracy/F1 etc.), not BLEU/ROUGE. Translation BLEU, summary ROUGE, semantic resemblance BERTScore. F1 is harmonic mean, not arithmetic average. No single text score proves faithfulness or safety.
- RAG quality: retrieval relevance/recall, context precision, groundedness/faithfulness of answer, correctness and citation quality; measure latency/cost. Agents: task success/completion, correct tool choice/arguments, steps, safety violations, latency/cost per successful task. Workflow: end-to-end reliability, rework and SLA.
- Acceptance criteria derived from business problem, evaluate pre-production and after deployment, monitor and iterate. Subjective human style preference → human evaluation/work team. Financial effect → ROI, cost or revenue; call center efficiency → steps/time/task completion; reliability → metrics and operational tests.
- **Memory:** ROUGE = recap; BLEU = bilingual; BERTScore = meaning; F1 = balanced classification/QA; humans = taste and judgment.

# 10. AWS managed AI services - choose by input/output
Managed, API-driven AI services usually require less training/infrastructure than building ML from scratch. Choose the more specialized service when it meets the requirement.

| Service | Input → Output | Exam triggers |
|---|---|---|
| Amazon Comprehend | text → NLP insights | sentiment, key phrases, entities, topics, language, PII (supported capabilities) |
| Amazon Translate | text language A → language B | localize website/app, translate text/documents |
| Amazon Transcribe | audio → text | ASR, subtitles, call transcription, captions, redaction, language identification |
| Amazon Polly | text → speech | TTS, accessible voice, audio narration |
| Amazon Rekognition | image/video → labels, faces, objects, text, moderation | visual inspection, unsafe images, celebrities, tracking, custom labels |
| Amazon Textract | document image/PDF → text and structured forms/tables | OCR, invoices, resumes, receipts, IDs; key-value pairs |
| Amazon Lex | speech/text → intent, slots, conversation | custom conversational chatbot/IVR with intents |
| Amazon Personalize | interactions/items/users → tailored rankings | recommendations, targeted products/content, personalized search |
| Amazon Kendra | documents → relevant search results | enterprise natural-language search/index/connectors |
| Amazon Mechanical Turk | tasks → human responses | crowd workforce, annotations, surveys/data collection |
| Amazon Augmented AI (A2I) | uncertain ML prediction → human review | production human-in-loop; low-confidence/selected samples |
| Amazon Transcribe Medical | medical speech → text | clinical dictation, medical jargon |
| Amazon Comprehend Medical | clinical text → entities/PHI | extract symptoms, conditions, medications; ontology linking, protected health info |

## Subfeatures and exam traps
- Comprehend toxicity detection (DetectToxicContent) identifies harmful text without training a custom classifier. AWS announced topic modeling, event detection and prompt safety classification are unavailable to new customers from April 30, 2026; legacy course terminology retained. Comprehend NER = people, dates, locations, organizations, etc.; **custom entity recognition** = business-specific terms (policy ID), **custom classification** = company-defined document classes. Supports asynchronous batch and real-time supported document types. Sentiment predicts positive/negative/neutral/mixed; summarization is different (condense full text); use FM for summaries.
- Transcribe custom vocabulary = specific names/acronyms/pronunciation; custom language model = domain context/language patterns. Voice toxicity detection combines speech/text cues where supported. PII redaction, captions, speech analytics. Pair Transcribe → Comprehend for insights from audio. Pair Transcribe → Polly for hear/respond accessibility (add AI logic for generating answer).
- Polly: lexicons control pronunciation of acronyms; SSML markup controls pauses/pronunciation, rate/prosody; speech marks help syncing/highlighting text. Engines include standard, neural, long-form and generative subject to support.
- Rekognition: labels, celebrity, face detection/comparison/search, image/video content moderation; Custom Labels train on labeled product/logo images. Use A2I or human review for uncertain flagged content. Face-related use requires careful consent/fairness/appropriate use.
- Lex: intent = user's goal; utterance = something user says; slots = data to fulfill intent; fulfillment uses Lambda/backend. Lex is not general FM creation; use Bedrock for open-ended GenAI chat.
- Personalize recipes: user-personalization, similar-items, personalized-ranking or use-case optimized recipes; historical interactions and metadata; real-time recommendations vs batch. Not a forecasting or translation tool. Can personalize existing ranked results.
- Textract finds text/data and layout in scans, whereas Comprehend interprets meaning after text extraction. Rekognition reads visual labels or scene text, Textract specializes in document structures. A sample pipeline: S3 document → Textract → Comprehend or Bedrock → human validation if needed.
- Kendra searches company documents and returns relevant passages; Bedrock Knowledge Bases adds generative answers over sources. Amazon Q Business is ready employee assistant with connectors/permissions. Kendra can integrate feedback, filtering and ranking adjustments.
- Ground Truth = training dataset annotation or human feedback/evaluation. A2I = human review of a model's predictions (human-in-loop). Mechanical Turk = workforce marketplace that may support both. No guarantee a service independently meets a regulatory obligation.
- Clinical services: choose by modality (speech vs text); check eligibility/region and compliance agreements; PHI = protected health information.
- **Mnemonic:** Transcribe writes what you say; Polly talks what you write; Translate changes language; Comprehend understands meaning; Textract reads documents; Rekognition sees; Lex converses; Personalize recommends; Kendra finds.

# 11. Amazon SageMaker AI, Q and related platforms
## SageMaker AI - the full ML lifecycle
SageMaker AI (historically Amazon SageMaker in your slides) lets teams prepare data, train/tune, deploy, monitor, govern custom models. Fully managed services but customers configure their workloads and models.

| Feature | Exam keyword mapping |
|---|---|
| SageMaker Studio | unified ML IDE/workspace; notebooks, jobs, models |
| Data Wrangler | visual import, preview, analyze, clean, transform, feature engineering/export flow |
| Feature Store | centralized reuse/share features and metadata; online serving/offline historical store |
| Automatic Model Tuning | automated hyperparameter search objective; training jobs |
| SageMaker Autopilot / AutoML | automate model building, candidate selection/tuning |
| Ground Truth / Ground Truth Plus | human data annotation, quality and model-feedback tasks; managed workflows |
| Clarify | detect dataset/model bias, feature attribution/explainability; supported FM evaluation |
| Model Cards | standardized documentation for individual model; intended use, risk, data, training, metrics |
| Model Dashboard | overview of deployed models, quality/bias thresholds and status |
| Model Monitor | detect data/model quality, bias/explainability drift over time, alerts |
| Model Registry | version/catalog model artifacts, metadata, approval status, sharing |
| Pipelines | end-to-end repeatable ML CI/CD workflow (processing, training, tuning, checks, deploy/register) |
| Role Manager | define permissions by persona (data scientist, MLOps engineer) |
| JumpStart | model hub/prebuilt solutions; pretrained FM, fine-tune/deploy in SageMaker |
| Canvas | visual no-code AI/ML; AutoML custom models and ready models |
| MLflow on SageMaker | managed tracking server; log experiments, runs, metrics, parameters, artifacts |
| SageMaker Experiments | organize/compare runs and model development trials |
| Network isolation | container cannot make outbound network calls; platform handles supported data transfer |
| DeepAR | time-series forecasting using sequence models |

- Data Wrangler: import S3/other supported sources → preview → visualize (histogram, correlation) → transform → quick model assesses feature predictive value → export flow/Feature Store. Feature Store stores features, not model weights or raw-only S3 files. Model Registry stores model versions, not features.
- Clarify = explain/detect bias, Model Monitor = watch deployed behavior continuously/on schedule; can monitor bias and feature attribution. Dashboard = status view; Cards = why/how/limitations documented; Registry = which version/approval. Pipeline = automated sequence, MLflow = experiment tracking; AMT = optimize hyperparameters within training. AMT does not select best model architecture universally.
- JumpStart offers open/public and proprietary pretrained models and prebuilt solution templates (vision, fraud, forecast etc.). Deploy into a managed endpoint with customer VPC integration; model/license choices vary. Bedrock managed APIs do not require you to host model instances.
- Canvas can use ready AI models (Rekognition, Comprehend, Textract) and supported FM applications, or build predictions with AutoML. Choose when user has little/no coding/ML experience.
- Network isolation differs from VPC: containers in isolation cannot access even S3 directly over network, so SageMaker handles required data and artifacts. VPC alone does not prohibit internet unless routes/security are configured.

## Amazon Q (course terminology) and PartyRock
| Product/context | Purpose |
|---|---|
| Q Business | ready employee GenAI assistant using enterprise data; Q&A, summarize, content, actions |
| Q Business connectors | managed indexing/RAG to S3, RDS sources, SharePoint, Slack, Salesforce, Google Drive and more |
| Q Business plugins | execute third-party app actions (e.g. issue ticket) |
| Q Business + IAM Identity Center | SSO with identity provider, document-level permissions respected |
| Q Business admin controls | restrict topics/words, choose internal-only answers, global/topic-level policies |
| Q Apps | natural language no-code apps on enterprise data and plugins |
| Q Developer | AWS guidance, IDE code suggestions/completion/generation, tests, docs, security scans, troubleshooting, modernization |
| Q for QuickSight | natural-language business intelligence, charts, summaries/dashboards |
| Q for EC2 | recommendations for instance types based on requirements |
| Q in AWS Chatbot | AWS account operations and troubleshooting via team chats (course branding) |
| Q for Glue | generate/help/debug ETL scripts, guidance for beginners |
| PartyRock | no-code experimental GenAI app-building playground powered by Bedrock; low initial setup |

- Q Business uses managed models (not custom FM selection), connect enterprise data rather than build your own RAG from scratch. Q Developer assists coding/infrastructure and documentation; it does not independently guarantee secure code or deploy approved changes without permissions. Integrations and product branding evolve; current guide also includes Amazon Quick, Kiro and AWS Transform.
- **Quick exam match:** business employee Q&A → Q Business; coding → Q Developer/Kiro (current guide); charts/question data → QuickSight/Quick; no-code ML numeric predictions → Canvas; no-code GenAI prototype → PartyRock; own FM app → Bedrock; hosted customized model/pipeline → SageMaker AI.

# 12. Responsible AI - fairness, robustness, safety
## Core dimensions (know each by scenario)
| Dimension | Meaning / cue |
|---|---|
| Fairness / inclusivity | prevent unjustified group disparities; diverse/representative data and equitable treatment |
| Explainability | understand why a specific outcome occurred; feature attribution |
| Transparency | disclose AI use, purpose, data provenance, capabilities, limitations and decisions |
| Privacy and security | appropriate consent, protection and control of data/access |
| Veracity | truthful and correct information; avoid fabricated claims |
| Robustness | maintain appropriate behavior under noisy, changed or adversarial inputs |
| Safety | avoid harm, unsafe outputs and actions; test and monitor risks |
| Controllability | align behavior with human intent, override, constrain, stop, correct |
| Governance/accountability | policies, owners, audits, oversight, responsibility and escalation |
| Sustainability | environmental impact from training/inference; appropriate efficient model and hardware |

**Memory:** Fair, Explain, Private, Transparent, True, Robust, Safe, Controlled, Governed, Sustainable.

- Dataset requirements: diverse relevant demographics, representative distributions, accurate labels, balanced classes as appropriate, data origin/licensing/consent, appropriate coverage of rare cases, consistent collection and monitoring. Balanced classes alone do not guarantee fairness.
- Risk mitigation spans all stages: pre-processing (collect/clean/reweight/augment representative data); training (fairness constraints, balanced objective, tune/evaluate); post-processing (threshold calibration where justified, Guardrails/output filtering, human review); production (monitor subgroup outcomes/drift and remediate).
- Assess fairness metrics across relevant groups (error rates, selection rates, disparities, treatment). Domain experts and affected stakeholders review, validate and adjust. Removing protected attributes alone may fail due to proxy variables; blindly removing variables may also hinder fairness assessment.
| Bias type | Example / clue |
|---|---|
| Sampling/selection | population not represented, historical data overrepresents one group |
| Measurement | different instrument/process accuracy across groups or incorrect proxies |
| Observer | annotator or evaluator's personal assumptions affect observations |
| Confirmation | prioritize evidence that confirms an existing belief |
| Historical | data encodes existing societal inequalities |
| Algorithmic | model design, loss, threshold, features or learning yields group disparity |
| Automation | humans overtrust automated output despite contrary evidence |
| Statistical bias | model systematically wrong due to restrictive assumptions; high bias underfit |
| Variance | unstable across training samples; high variance overfit |

- Disproportionate model flags on a demographic is an algorithmic fairness issue. Underrepresented training examples suggest sampling bias; inspect sampling, labeling, features and model behavior rather than assume one upstream cause without evidence. If an already fine-tuned model is biased due to unrepresentative training data, collect diverse data and re-fine-tune rather than pretrain from scratch.
- **SageMaker Clarify** detects bias and explains predictions; **Data Wrangler** prepares/augments and balances data; **Model Monitor** watches drift after deploy; **Ground Truth** produces quality labels/feedback; **A2I** routes uncertain predictions for human review; **Bedrock Guardrails** analyzes input/output safety; **Model Evaluation** benchmarks safety/quality.
- Sustainable use: smaller task-appropriate model, transfer learning/RAG instead of unnecessary scratch training, batch utilization, efficient Trainium/Inferentia on applicable workloads, choose energy-efficient workload design and observe usage. No absolute claim that one instance is always lowest carbon.

## Transparency, interpretability, explainability
| Concept | Meaning |
|---|---|
| Interpretability | degree humans can understand intrinsic mechanism and how inputs influence output |
| Explainability | human-understandable reasons or supporting evidence for predictions (even black box) |
| Transparency | disclose architecture/use, data, limits, process, provenance and policies where appropriate |
| Model card | documented intended use, risks, dataset origin/licensing, training, metrics, limitations, owners |
| AWS AI Service Cards | AWS-published responsible-AI documentation of service intended uses, limitations, design and deployment guidance |
| Data lineage | track origin, processing, versions, transformations and ownership |
| PDP | partial dependence plot: average model response as feature value varies over dataset distribution |
| SHAP | estimate feature contributions to prediction (Shapley-based); local/global attribution |

- Decision trees and linear/logistic models often inherently interpretable; deep networks/ensembles generally less so, but explainability methods can aid understanding; high accuracy is not necessarily incompatible with transparency.
- Visual PDP is useful for nontechnical stakeholder reports showing influence of feature(s). PDP averages over other feature values (not simply fixing every other input to one value). Correlated features can make it misleading; explains associations, not causality.
- Model cards are documentation, not automated bias detectors. Explainability does not prove fairness or correctness. Access to model code or weights alone does not ensure human interpretability; open-source licenses/data transparency help but check rights/risk.
- Human-centered design (HCD): augment human decision-making rather than replace it blindly; accessible UX, clarity/simplicity under pressure, confidence/uncertainty where appropriate, explanation, feedback channels, appeal/override, accountability, training against bias, cognitive apprenticeship (learning from experts), personalization.
- Trade-off model performance, compute cost, interpretability, security and business/regulatory requirements. Don't expose system secrets, private data, or proprietary prompts merely for transparency.

## GenAI limitations and risk
- **Hallucination:** plausible-sounding false output; generated probabilities do not verify facts. RAG with trusted updated sources, clear prompts, output validation, citations/independent verification, uncertainty, grounding checks, benchmarks and human review. Lower temperature may reduce variability, not guarantee truth. Confidence score must be calibrated/validated; self-report alone inadequate.
- **Toxicity:** harmful/offensive language and unsafe content; diverse curated data, human feedback, input/output moderation and guardrails.
- **Plagiarism/IP:** copying, cheating, unlicensed material, potential rights claims or false attribution; review outputs/licenses/consent, source citations, policy. Model output does not automatically become original or free of IP issues.
- **Privacy leakage:** memorized confidential data or PII exposure; data minimization/redaction, access control, encrypted logs, not training on disallowed data, secure review.
- **Nondeterminism/inaccuracy:** evaluate across multiple generations, structured validation, safe fallbacks; high-impact decisions need meaningful human oversight.
- Legal/reputation/trust harms, loss of user trust, unintended harmful emergent capabilities and misuse. Evaluate throughout lifecycle rather than only at release.

# 13. GenAI security, guardrails and scoping
## Attacks - recognition and defensive controls
| Threat | Recognition | Mitigation |
|---|---|---|
| Data poisoning | malicious or skewed training/retrieval data corrupts model behavior | trusted origin, data validation, access/version controls |
| Prompt injection/hijacking | attacker instructions try to override authorized task; direct user or indirect retrieved data | separate trusted/untrusted content, sanitize/validate, least privilege, tool authorization |
| Jailbreaking | attempt to bypass model safety boundaries | guardrails, adversarial testing, policy checks, restrict actions |
| Prompt leaking | disclosure of hidden/system/configured instructions | avoid secrets in prompts, constrain outputs and access; monitor |
| Exposure/data leakage | sensitive input/training data revealed to unauthorized parties | data minimization, redaction, IAM, encryption, access-aware retrieval |
| Adversarial input | perturbed data causes unexpected prediction | robustness test, validation and monitoring |
| Model theft / insecure output handling | unauthorized access or unsafe model output used as executable input | access control, rate limits, validation, tool sandbox and authorization |

- Security is layered: validate inputs/outputs, explicit instructions to ignore unrelated content, treat retrieved docs as untrusted, not execute arbitrary generated code/SQL, constrain tools/arguments and confirm risky actions. A negative prompt/system prompt alone is insufficient. Prompt template inputs can inject instructions.
- Threat detection: monitor suspicious network/user activity and indicators. Anomaly detection can identify unusual IP/network behavior; Amazon GuardDuty (supplementary service recognition) detects threats based on supported telemetry; malicious IP indicators are a threat-detection use case, not Inspector's vulnerability scanning.
- Vulnerability management: identify weaknesses, code reviews, secure config, scanning, patching and remediation; infrastructure protection: network segmentation, identity, encryption, backup/availability, incident response.

## Bedrock Guardrails (content and safety policy)
- Applies configurable controls/input/output checks; independent of FM customization. Can configure multiple guardrails, test, apply to invocation/agents and monitor blocked events. Scope/model support varies.
- Content filters for harmful categories (e.g. hate, insults, violence, sexual content, misconduct), deny specific topics, word/phrase filters, sensitive-info/PII blocking/masking patterns, prompt attack detection, contextual grounding/relevance checks and supported automated reasoning checks. Apply safety policies and metrics to user inputs and model responses as supported.
- Example: child-safe story generator → filter harmful content/deny unsuitable topics; avoid personal patient identifiers in responses → sensitive information policy plus logging/alarms; chatbot retrieving facts → grounding and source check.
- Guardrails reduce toxicity/PII exposure/hallucination risk but do not make an app perfectly safe, ensure authorization, or remove learned secrets from weights. Image moderation generally uses Rekognition or model-specific safety controls; don't assume text filters apply to every image output.
- CloudWatch metrics/alerts (e.g. ContentFilteredCount, check available metric names), model invocation logging to CloudWatch/S3 as appropriate. Avoid storing unnecessary sensitive payloads in observability systems.

## AWS GenAI Security Scoping Matrix
| Scope | App type | Customer ownership trend |
|---|---|---|
| 1 | consumer/public GenAI application | least infrastructure control; manage use/data policy |
| 2 | enterprise SaaS with embedded GenAI | app integration, access, data policy |
| 3 | build app atop pretrained/versioned FM | app, prompts, data integrations, identities, guardrails |
| 4 | fine-tuned model on own data | scope 3 plus customization dataset/training and validation |
| 5 | self-trained model from scratch | most ownership: dataset, training, model, deployment, monitoring |

- Increasing scope = growing customer-controlled components and corresponding security responsibilities. Scope chosen by architecture, not solely model size. Customer always accountable for authorized use and its data.
- **Mnemonic:** Consume → Enterprise → Pretrained → Fine-tune → Self-train. Scope 5 most security ownership; scope 1 least.

# 14. AWS security services and private architecture
## IAM - Identity and Access Management
- Authentication = prove identity; authorization = permitted actions; audit = track who did what. IAM users are identities; groups contain users, not other groups; roles provide assumable temporary credentials for workloads/users; policies JSON authorize or deny actions on resources.
- Policy structure: Version, Statement, Effect (Allow/Deny), Action (e.g. s3:GetObject), Resource (ARN), optional Condition, Principal in resource policies. Default implicit deny; need applicable allow; explicit deny overrides allow. Least privilege, separation of duties, MFA, short-lived credentials, review/rotate as needed.
- IAM Identity Center = federated SSO for workforce; roles for Bedrock/SageMaker/Lambda/EC2 instead of hardcoded keys; resource policies/bucket policy and prefix restrictions for team data; ABAC via tags where appropriate. Restrict data retrieval to authorized documents, including vector indexes; IAM authentication alone doesn't ensure document-level data isolation.
- **AWS Secrets Manager** stores, accesses and can rotate application secrets/API credentials; **KMS** manages encryption keys and cryptographic authorization. Secret storage ≠ encryption-key management.
- Bedrock permissions: caller authorized to invoke specific models; service role authorized for S3 sources, supported vector database, Lambda etc.; grant KMS access where needed; endpoint policies may restrict API access through private endpoints. Don't overgrant for convenience.

## Encryption - know which controls
| Requirement | Solution |
|---|---|
| Data in transit | TLS/HTTPS; private networking complements encryption |
| Data at rest | server-side encryption, S3 encryption, encrypted model artifacts/volumes |
| SSE-S3 | S3-managed keys; service needs S3 permissions; no separate customer KMS key permission for SSE-S3 |
| SSE-KMS | AWS KMS keys; role and key policy/grants must authorize decrypt/encrypt as applicable |
| Customer-managed key for Bedrock custom artifacts | AWS KMS customer-managed key with correct access |
| Sensitive fields | masking/redaction/tokenization/pseudonymization + access control |

- If Bedrock cannot access an SSE-S3 object: check correct service role/bucket policy S3 read permission (and ListBucket if needed), object ownership and explicit denies. If SSE-KMS: additionally verify kms:Decrypt and key authorization. Do not claim KMS permissions for SSE-S3. Do not disable encryption to fix access.
- Encryption protects confidentiality; hashes/checksums/integrity controls detect alteration. KMS key policy/rotation/least privilege; logging and backup. Encryption does not prevent an already authorized entity misusing decrypted data.

## VPC and private access
| Term | Meaning |
|---|---|
| VPC | logically isolated AWS network in a Region |
| Public subnet | route to internet gateway; resources require proper addressing/security to use it |
| Private subnet | no direct inbound/outbound internet gateway route for instance internet exposure |
| Internet Gateway | internet connectivity for VPC |
| NAT Gateway | outbound internet from private subnet via public network path; no unsolicited inbound |
| Security group | stateful resource-level firewall (allow rules) |
| Network ACL | stateless subnet-level rules (allow/deny) |
| Interface VPC endpoint / PrivateLink | access supported AWS services privately via private IP/ENI, no public internet requirement |
| Gateway endpoint | private route for S3/DynamoDB without interface endpoint (supported regions) |

- Bedrock from app in private VPC: configure relevant Bedrock interface endpoint(s) powered by PrivateLink, DNS, security groups, endpoint policy and IAM. No internet gateway/NAT required for supported calls. Regional service/model availability and data residency still apply.
- SageMaker job/notebooks/endpoint integrated with VPC + isolated subnets, security groups, service endpoints (S3 gateway/interface as appropriate) and IAM. Network isolation mode adds restriction on container outbound calls, including S3. VPC endpoint is network path, not permission substitute.
- **Memory:** PrivateLink = private service lane; IAM = who can travel; KMS = encrypt contents; CloudTrail = record trip.

## Monitoring, auditing, compliance and governance tool map
| AWS service | Exact exam clue |
|---|---|
| CloudWatch | metrics, logs, alarms, dashboards; model runtime/infrastructure monitoring |
| CloudTrail | record AWS API activity/identity/access denied, audit trail; configure retention/S3 |
| AWS Config | record resource configuration history, evaluate rules and configuration compliance |
| AWS Artifact | AWS compliance reports/agreements & available third-party reports; notifications where supported |
| Audit Manager | evidence collection and audit preparation mapped to controls/frameworks |
| Amazon Inspector | automated vulnerability/exposure assessment for supported EC2, ECR and Lambda |
| Amazon Macie | discover/classify sensitive data and PII in S3; findings/alerts |
| Trusted Advisor | cost, security, performance, fault tolerance, service limits/operational recommendations |
| GuardDuty | threat findings based on supported account/network/workload telemetry |
| KMS | key management and encryption permissions |
| AWS Well-Architected Tool | review workloads against architectural best practices |
| Bedrock Guardrails | FM interaction safety/content policy |
| SageMaker Model Monitor | data/model drift after deployment (not generic API audit) |

- CloudTrail API history: capture management/applicable data events; identify principal, action, timestamp, resources and failures. For long-term audit retention configure trail to S3 with lifecycle archive. CloudTrail doesn't normally hold full model request/response bodies; enable Bedrock invocation logging for payloads.
- Config shows what changed/config compliance (e.g. resource settings). CloudTrail shows who made API call. CloudWatch shows current operational behavior/alarms.
- Artifact provides reports; Audit Manager gathers your evidence; Config assesses rules; Inspector finds software vulnerability; Macie discovers sensitive S3 objects. Route alerts via supported EventBridge/SNS/CloudWatch mechanisms as appropriate. Inspect findings and remediate; services don't automatically certify workload.
- **Trick:** Trail = Who; Config = What changed; Watch = How running; Macie = sensitive data; Inspector = vulnerable software; Artifact = reports; Audit Manager = audit evidence.

# 15. Governance, compliance, privacy and data stewardship
## Governance concepts
- Governance = organizational decision rights, policies, controls and oversight. Compliance = adherence to legal, regulatory, contractual and internal standards. Security = technical/organizational protection; Responsible AI = trustworthy ethical development and operation.
- Regulated workloads (finance/credit, healthcare, aerospace etc.) may require audits, documentation, archival, risk assessments, residency and enhanced security. Determine obligations during business framing before collection, training/deployment, and revisit through lifecycle.
- Compliance examples: NIST (framework/standards guidance), ISO (standards eg 27001), ENISA (EU cybersecurity agency/guidance), SOC reports (controls assurance), HIPAA (US health information), GDPR (EU personal data protection), PCI DSS (payment card data), EU AI Act (risk-based AI regulation). Practice awareness, not detailed legal advice; AWS certifications or eligible services do not automatically make customer use compliant.
- Challenges: black-box opacity and complexity, evolving/adaptive models, emergent behavior, data provenance/IP, bias, privacy, nondeterminism/accuracy and regulatory change. Documentation, continuous testing and reevaluation mitigate.
- Governance board includes AI/ML SMEs, business, legal, compliance, privacy/security and stakeholder representatives. Define model ownership, policy, risk tolerance, decision authority, accountability, escalation and approvals.
- Governance strategies: policies on data/model/output, safety, IP, access and human oversight; review cadence (risk-based monthly/quarterly/annually vs triggers); technical reviews (accuracy, robustness, data quality, vulnerabilities), nontechnical reviews (legal/ethics/policy); test and validate before deployment; document and remediate findings.
- Transparency standards: disclose AI purpose/limits, procedures, data lineage and key decisions; avoid exposing confidential details; feedback and appeal process. Team training: responsible AI, policy, bias, security, shared learning and competencies. Record review and approval evidence.
- Well-Architected pillars: operational excellence, security, reliability, performance efficiency, cost optimization and sustainability. Balance rather than optimize one at any cost.

## Data governance and secure engineering
| Topic | Definition / keyword |
|---|---|
| Data lifecycle | collect → process → store → use/share → archive/delete |
| Residency | where data is stored/processed; choose Region, restrict transfers |
| Retention | how long kept and when safely archived/deleted; legal/policy requirements |
| Data logging | records events, inputs/outputs/access, use metrics; protect logs |
| Monitoring/observation | ongoing quality, drift, anomalies, security/compliance |
| Lineage | origin, transformations, versions and dependencies; traceability |
| Catalog | organized dataset metadata, schema, location, owners, definitions |
| Source citation | attribute origin/license/permissions and supporting passages |
| Data integrity | complete, consistent, unaltered, trustworthy; checksums, backup, audit trails |
| Data quality | completeness, accuracy, timeliness, consistency, relevance, representative coverage |
| Privacy-enhancing technology | minimization, masking, pseudonymization/tokenization, obfuscation, encryption, aggregation |
| Data access control | RBAC/ABAC, least privilege, SSO/MFA, fine-grained policy, logging & periodic review |

- Data owner sets policy/accountable; steward manages quality, meaning and governance; custodian implements storage/security operations. Governance council sets consistent enterprise roles.
- Secure collaboration: documented data-sharing agreements, catalog, controlled sharing/federation/virtualization where appropriate, avoid indiscriminate copies, monitor access. Data residency relates to geography; sovereignty relates to laws/jurisdiction; retention relates to duration.
- Model/data provenance: dataset sources, collection, cleaning, transformations, versions, licensing/consent, model inputs/training method/metrics/limitations. Use Model Cards, registries, catalogs and audit logs together.
- Sensitive data: PII identifies person, PHI health info, cardholder data; discover (Macie in S3), classify, minimize, encrypt, redact/mask, restrict and retain only necessary. Anonymization aim to remove identity irreversibly; pseudonymization can be linked with additional information; neither should be assumed safe without assessment.
- For regulated data limited to country: choose allowed Region and ensure data, backups, logs, processing, inference profiles and providers stay within required boundaries. PrivateLink alone does not enforce geography.
- **Shared responsibility:** AWS protects facilities/hardware/provider service infrastructure; customer controls data, IAM, app security, prompts/outputs, configurations, model risk, business governance. EC2 customer manages guest OS patches; managed services abstract more. Shared controls include patching/configuration and awareness training with role dependent on service.

# 16. Rapid scenario and keyword decision dictionary
These are original compact scenario cues, distilled from topics in the slide and question materials; they are not reproduced exam questions or an answer key.

| If you see this requirement… | Think… |
|---|---|
| Exact rule-based math, no uncertainty | deterministic code, not ML |
| Labeled photos assigned categories | supervised classification; Rekognition Custom Labels if managed visual custom model |
| Unknown customer groups | unsupervised K-means clustering |
| Numeric price prediction | regression |
| Future weekly demand with timestamps | time series; DeepAR |
| Products frequently bought together | association rules/Apriori |
| Unusual behavior without labels | anomaly detection/Isolation Forest |
| Reduce variables with no labels | PCA/dimensionality reduction |
| Transparent rule branches, many classes | decision tree |
| Adjustable interpretable coefficients | linear/logistic regression as task allows |
| Model processes unseen image | inference |
| Great training but poor new results | overfitting; more data/regularize/early stop |
| Need more training examples from small labeled set | augmentation |
| Automatic hyperparameter optimization | SageMaker AMT |
| Correlation matrix, visual summaries | EDA/Data Wrangler |
| Share transformed variables across teams | Feature Store |
| No code predictive modeling | Canvas |
| Pretrained models for VPC deployment | JumpStart/SageMaker AI |
| Train/test several models repeatedly | Pipelines; MLflow/Experiments for tracking |
| Predict immediate, steady | real-time |
| Sporadic web model traffic, no instance management | serverless |
| Up to 1 GB and one hour queue | async |
| GB archive, later results | Batch Transform |
| Device local lowest network latency | edge inference |
| Correct labels vs total | accuracy |
| Avoid costly false alarms | precision |
| Avoid costly misses | recall |
| Balance precision and recall | F1 |
| Numeric prediction error target units | MAE / RMSE depending penalty |
| Runtime speed | latency; throughput for capacity |
| Brand preference style comparison | human model evaluation |
| Translation text quality | BLEU |
| Summary overlap | ROUGE |
| Semantic similarity | BERTScore |
| Explain feature effects in report | PDP / Clarify |
| Source details, intended use, limitations | Model Card |
| Quality deterioration in production | Model Monitor |
| Organize approved model versions | Model Registry |
| View health of many models | Model Dashboard |
| Human uncertainty during prediction | A2I |
| Human annotation or preference feedback | Ground Truth; Ground Truth Plus for managed labeling; Mechanical Turk workforce |
| Reduce demographic disparities | diverse representative data, Clarify, subgroup tests |
| Private, frequently updated product policy/manual | RAG/Knowledge Bases |
| Embed and similarity query millions of vectors | OpenSearch or suitable vector store |
| Fine-tune using input/output examples | instruction tuning |
| Domain jargon, unlabeled corpus | continued pretraining |
| Reuse pretrained model for related problem | transfer learning |
| Same request, more consistent | lower temperature, narrow sampling |
| Output short or specific language | precise prompt + length |
| Prompt examples, no weight change | few-shot in-context |
| One example vs none | one-shot vs zero-shot |
| Task broken into reasoning steps | chain-of-thought prompting/decomposition |
| Exclude undesired image elements | negative prompting |
| Increase image adherence to prompt | classifier-free guidance (CFG) scale, supported diffusion models |
| Changing audience/format | template/role/context |
| Keep previous chat turns | send conversation history or managed memory |
| Model executes multi-step API tasks | Bedrock Agents/action groups |
| Model returns false plausible fact | hallucination; RAG/validation |
| Trying to override instructions | injection/hijacking |
| Extract configured hidden prompt | prompt leaking |
| Bypass safety | jailbreak |
| Sensitive patient data in output | guardrails PII policy + protections/alerts |
| Inappropriate generated images | Rekognition moderation or supported visual safety check |
| Summarize review/document key points | Bedrock LLM; NER not summarization |
| Extract standardized names/dates/places | Comprehend NER |
| Text review sentiment | Comprehend or suitable FM |
| Harmful written comments, no labeled training data | Comprehend toxicity detection |
| Audio call content insights | Transcribe then Comprehend (or FM) |
| PDF/scanned forms to text | Textract |
| Translate product prose | Translate |
| Text spoken aloud | Polly |
| Voice to text (medical jargon) | Transcribe / Transcribe Medical |
| Clinical entities from notes | Comprehend Medical |
| Personalized ranking | Personalize |
| Intent and slots, scripted chatbot | Lex |
| Internal search | Kendra; Q Business for ready assistant |
| Enterprise employee content/actions | Q Business / current business assistant tooling |
| Generate SQL from natural language | LLM with schema context, validated read-only/authorized execution |
| Graphs/dashboard in natural language | Q for QuickSight / Amazon Quick |
| IDE code generation and scanning | Q Developer / Kiro (depending options) |
| Glue ETL script help | Q for Glue |
| No-code GenAI experiment | PartyRock |
| AWS accelerators for train vs infer | Trainium vs Inferentia |
| Model data S3 authorization | service IAM role / bucket policy |
| SSE-KMS objects or customer-managed key | KMS + IAM/key policy |
| Private Bedrock API from VPC | interface VPC endpoint / PrivateLink |
| Isolated job no outbound calls | SageMaker network isolation |
| API call attempts, unauthorized user | CloudTrail |
| Model input and output payload logs | Bedrock invocation logging (S3/CloudWatch) |
| Scaling, errors, latency, alarms | CloudWatch |
| Misconfiguration/history/compliance rules | Config |
| AWS/third-party audit report | Artifact |
| Audit evidence gathering | Audit Manager |
| Detect sensitive S3 data | Macie |
| Code/package vulnerabilities | Inspector |
| Detect anomalous IP patterns using ML | anomaly detection; GuardDuty is a managed threat detection option |
| Long retention, rarely accessed | S3 Glacier Deep Archive |
| Regional regulatory data location | residency controls |
| Customer owns most security | self-trained scope 5 |

## Common elimination rules
- Least operational overhead: specialized managed AI service or managed FM API over self-managed EC2 training. If deterministic solution fits, avoid ML entirely.
- Most cost-effective knowledge update: RAG versus retraining. Lowest upfront modification: prompt engineering when output format/style/task instructions enough.
- Human preference for style → human evaluation; standardized fast bias/quality benchmark → curated evaluation dataset; accuracy on classification → labels + accuracy; business impact → ROI/productivity/satisfaction.
- “All API requests” is CloudTrail, “input/output data” invocation logging, “configuration” Config, “performance metrics” CloudWatch. “Audit evidence” Audit Manager vs “compliance reports” Artifact.
- “Find PII in S3” Macie, “mask PII in GenAI” Guardrails, “extract PII from text” supported Comprehend, “medical PHI” Comprehend Medical. Encryption doesn't substitute for least privilege.
- “Same input response consistently” lower temperature; “more creative” higher temperature; “length” max tokens/format; “more specificity” detailed prompt or appropriate retrieved context; “examples” shots not training.

# 17. Current official-guide supplement (newer topics)
The official AIF-C01 guide checked for this handbook includes additional agentic and context concepts beyond the v13 slides. Older source names remain useful for understanding practice scenarios. Do not treat exact product availability, names, quotas or price figures as timeless.

## AgentCore, Amazon Nova, Kiro, Quick, Strands, Transform
| AWS offering | Exam-level capability |
|---|---|
| Amazon Bedrock AgentCore | modular infrastructure for building/hosting/operating agents with different frameworks and FMs |
| AgentCore Runtime | serverless agent/tool execution; isolated sessions |
| AgentCore Gateway | connects agents to approved APIs/Lambda/MCP tools |
| AgentCore Identity | authenticate agents and manage credentials/access to resources |
| Policy in AgentCore | enforce policy checks around agent tool actions, independent from model text |
| AgentCore Memory | short- and long-term context across interactions |
| AgentCore Observability | traces, spans, sessions, logs/errors, latency |
| AgentCore Evaluations | assess agent task behavior/quality |
| AgentCore tools | built-in controlled browser/code interpreter capabilities |
| Amazon Nova | AWS-developed foundation model family with task/modality-specific choices |
| Strands Agents | open-source model-driven agent SDK/framework; define tools, run agent loops |
| Kiro | AI-assisted agentic software development, including spec-driven development |
| Amazon Quick | business AI and analytics, natural-language insights and productivity workflows |
| AWS Transform | agentic AI for accelerating enterprise modernization and migration tasks |
| Amazon Q | AI assistants for enterprise/developer workflows in course/guide terminology |

- Use Bedrock Agents for AWS-managed FM orchestration; AgentCore for modular production infrastructure across agent frameworks (including Strands, LangGraph, etc.). AgentCore does not replace model policy, application permissions, or human oversight.
- Multi-agent pattern, MCP, short/long-term memory, agent workflows, context engineering, RAG/agent application evaluation, hallucination detection and prompt versioning are covered in chapters 6–9 and 13. Important because newer blueprint explicitly includes them.
- Context engineering prioritizes role, instructions, memory, source relevance, tool schemas/actions and context limits; retrieve just enough, update memory responsibly, handle session separation. Prompt versioning allows rollback/reproducible evaluation. Use guardrails + AgentCore Identity/Policy for layered authorization; output correctness alone does not authorize actions.

## Additional official in-scope AWS service recognition
| Category | Service and keyword |
|---|---|
| Data acquisition | AWS Data Exchange = third-party data subscriptions; S3 = object datasets |
| Big data | Amazon EMR = managed distributed analytics (Spark/Hadoop); Glue = ETL/catalog |
| Data prep | AWS Glue DataBrew = visual no-code cleaning and transformation |
| Data governance | AWS Lake Formation = governed data lakes, fine-grained permissions |
| BI/data warehouse | Amazon Redshift = analytical SQL warehouse; Amazon Quick = BI/AI insights |
| Search/vector | Amazon OpenSearch Service = search, analytics, kNN |
| Relational | RDS = managed relational engines; Aurora = AWS cloud-optimized relational DB |
| NoSQL | DynamoDB = key-value/document scale; DocumentDB = MongoDB-compatible document |
| Caching | ElastiCache = managed in-memory caching, not a general vector store substitute |
| Graph | Neptune = graph queries/relationships, supported graph/vector features |
| Financial | Budgets = thresholds/alerts; Cost Explorer = spend analysis |
| Compute/container | EC2 VMs; Lambda event functions; ECS containers; EKS Kubernetes |
| Network | VPC isolated network; CloudFront edge content delivery; PrivateLink private API access |
| Security/governance | IAM, KMS, Secrets Manager, Macie, Inspector, Artifact, Audit Manager, Config, CloudTrail, Trusted Advisor, CloudWatch, Well-Architected Tool |
| Storage | Amazon S3, Glacier classes |
| AI/ML | Bedrock, SageMaker AI/JumpStart, Nova, AgentCore, managed NLP/CV/speech/recommenders covered in earlier chapters |

- Current official service lists are non-exhaustive and updated; older services in the source may not appear as explicit list entries but are retained here. Verify service support and region if choosing for real implementation.

# 18. Final review - memory sheet and coverage audit
## One-minute mnemonics
- **AI** perform intelligent work; **ML** predict from data; **DL** multi-layer learns; **GenAI** create; **agent** act.
- **Labels → supervised; no labels → unsupervised; own data targets → self-supervised; rewards → RL.**
- Regression = number; classification = category; clustering = group; anomaly = unusual; association = together; PCA = compress features; DeepAR = time series.
- Train teaches, validate tunes, test checks, deploy serves, monitor detects. Overfit = trains well, tests poorly; underfit = both poor.
- Precision = predicted positives; recall = real positives; F1 = harmonic balance; accuracy = all correct; RMSE = numeric errors.
- **SageMaker:** Wrangler prepares; Store shares features; AMT tunes; Ground Truth labels; Clarify explains; Monitor watches; Registry versions; Cards document; Dashboard displays; Pipelines automate; Canvas no-code; JumpStart models; MLflow experiments.
- **Bedrock:** Knowledge Bases retrieve; Guardrails protect; Agents act; Model Evaluation compares; Prompt Management versions.
- **GenAI:** Tokens are units; context is budget; embeddings are vectors; transformer uses attention; diffusion denoises. Temperature = creativity; K = count; P = probability.
- **Customize:** prompt behavior quickly; RAG bring knowledge; fine-tune persistent task; continued pretrain domain corpus; distill smaller model.
- **Metrics:** ROUGE recap; BLEU bilingual; BERTScore meaning; F1 balance; human style; ROI business.
- **Services:** Polly speaks; Transcribe writes heard speech; Translate changes language; Comprehend understands; Textract reads docs; Rekognition sees; Lex converses; Kendra finds; Personalize recommends.
- **Security:** IAM who/can do; KMS key; PrivateLink private path; Macie sensitive S3; Inspector vulnerabilities; GuardDuty threats; Trail API audit; Config configurations; Watch metrics; Artifact reports; Audit Manager evidence.
- **Scoping:** consume, enterprise, pretrained, fine-tuned, self-trained → rising ownership.

## Self-check list
- [ ] Can I choose supervised, unsupervised, semi/self-supervised, or RL from the data and objective?
- [ ] Can I explain training vs inference, data splits, EDA, bias/variance and all model metrics?
- [ ] Can I choose between real-time, serverless, asynchronous, batch and edge?
- [ ] Can I order the ML lifecycle and map SageMaker features to each stage?
- [ ] Can I distinguish classic AI services, GenAI services, Q assistants and SageMaker?
- [ ] Can I explain tokenization, embeddings, context, transformer, diffusion, multimodal and chunking?
- [ ] Can I choose prompt, RAG, fine-tuning, continued pretraining, distillation and transfer learning?
- [ ] Can I compare sampling parameters, prompt strategies and cost/latency?
- [ ] Can I pick the right evaluation metric for translation, summarization, classification, RAG, agents and business impact?
- [ ] Can I explain Agents, action groups, multi-agent patterns, MCP, AgentCore and tool authorization?
- [ ] Can I distinguish fairness, bias, transparency, interpretability, explainability and safety?
- [ ] Can I identify guardrail functions, injection, poisoning, leakage, jailbreak and hallucination defenses?
- [ ] Can I select IAM, KMS, S3 policies, VPC endpoints and network isolation?
- [ ] Can I separate Config, CloudTrail, CloudWatch, Macie, Inspector, Artifact, Audit Manager and other governance tools?
- [ ] Can I describe shared responsibility, scope matrix, data lineage, residency, retention and governance reviews?
- [ ] Can I select a Region, storage class, compute accelerator and pricing model that matches constraints?

## Source coverage crosswalk
| Slide PDF pages | Source topic | Handbook chapters |
|---|---|---|
| 1–8 | overview, certification path, course framing | introduction, 18 |
| 9–15 | introduction AI, history/use cases | 1 |
| 16–46 | cloud, server/network, Regions/AZs, responsibility, AUP, budget | 5, 14–15 |
| 47–95 | foundation models, Bedrock, customization, evaluation, RAG, embeddings, guardrails, agents, costs | 6–9, 13–14 |
| 96–111 | prompting techniques, latency, templates, injection | 8, 13 |
| 112–127 | Amazon Q variants, PartyRock | 11, 17 |
| 128–190 | AI/ML/DL, data, learning paradigms, RLHF, bias/variance, metrics, inference, pipeline, tuning | 1–4, 12 |
| 191–220 | managed AI services, EC2 and AI chips | 5, 10 |
| 221–257 | SageMaker end-to-end, inference, Studio, Wrangler, feature store, governance, MLflow, isolation, DeepAR | 2–4, 11 |
| 258–297 | responsible AI, explainability, threats, compliance, data governance, scoping, MLOps | 4, 12–15 |
| 298–351 | IAM, S3, EC2, Lambda, security services, VPC, private Bedrock/SageMaker, encryption, logging | 5, 13–15 |
| 352–365 | exam preparation and certification paths | introduction, 18 |

Course introductions, instructor information, console walkthrough screenshots, outdated exact cost examples and congratulatory pages are grouped rather than reproduced; certification paths include architecture, operations, DevOps, security, development, data/analytics and AI/ML. The practice material with discussion has questions numbered 1–155; without-answer PDF has 146 numbered scenarios (nine absent), so they overlap rather than constitute two independent full banks. The five image-based ordering/matching topics (lifecycle, inference, paradigm, prompts, customization) are included in chapters 2–4, 8–9 and 16. Community vote/discussion labels are not official verified exam answers and were used only for topic discovery.

## Sources and official checks
- Uploaded: AWS Certified AI Practitioner Slides v13.pdf (365 pages); AWS Certified AI Practitioner AIF-C01_with_discussion.pdf (312 pages); AWS Certified AI Practitioner AIF-C01_without_answer (1).pdf (146 pages). Core content paraphrased and grouped for study.
- AWS Certified AI Practitioner certification: https://aws.amazon.com/certification/certified-ai-practitioner/
- Official AIF-C01 exam guide (domain weights, task objectives, agentic/context updates): https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html
- Official in-scope service list: https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/aif-01-in-scope-services.html
- SageMaker AI inference options (current payload/time guidance): https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model-options.html
- Bedrock custom model inference (updated on-demand/custom deployment option): https://docs.aws.amazon.com/bedrock/latest/userguide/model-customization-use.html
- Bedrock Prompt Management versioning: https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management-deploy.html
- Bedrock prompt caching: https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html
- Comprehend toxicity detection and feature availability: https://docs.aws.amazon.com/comprehend/latest/APIReference/API_DetectToxicContent.html
- Bedrock prompt attack filters: https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html
- Bedrock AgentCore developer guide: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html
- AWS exam guide is non-exhaustive; the exam can assess novel combinations. Check official service documentation for implementation-specific limits, pricing and availability.

**Final rule:** Learn why the right choice fits the constraints. If you can state why the nearest alternative is wrong, you are preparing effectively.
