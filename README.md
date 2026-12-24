# Business-Driven AI and Data Science for the Large-Scale Chosun Ilbo Archive

**Language:** English | [日本語](japanese-readme.md)

> **As the first author**, I published this work in a data science journal indexed in ESCI and Scopus. Through an R&D industry-academia collaboration between KAIST and Chosun Ilbo Media Institute, I developed an AI data science foundation for automatically detecting and structuring four-panel cartoons hidden inside a large-scale newspaper archive, turning the results into searchable data assets, a reusable YOLOv5_FPC detector, Chosun Ilbo News Library public service value, book publication, and downstream IP business output. From problem definition to data collection, labeling, YOLOv5 fine-tuning, AI model evaluation, large-scale inference, database construction, and public-service implementation, I led and implemented the end-to-end AI workflow.

## Project summary

- **Problem:** Four-panel cartoons were embedded inside tens of thousands of historical newspaper scans and could not be searched or curated at archive scale by hand.
- **What I built:** A labeled dataset, a YOLOv5 model adapted to 4x1 and 2x2 cartoon layouts, a batch detector, and curated metadata that linked detections back to archive pages.
- **Result:** The model was applied to **47,777** newspaper images and found **1,040** cartoon objects in **1,035** files. The work supported a public archive service and the commercially published book *Meongteongguri*, to which I contributed deep learning technology development and which was selected for **2025 Sejong Books (General Reading)**.
- **My role:** I led problem definition, archive collection, labeling, model training and evaluation, large-scale inference, metadata/database work, the reusable detector, analysis, visualization, and first-author writing.
- **Review or run:** Read the [paper](https://openhumanitiesdata.metajnl.com/articles/10.5334/johd.205), inspect the [public datasets and service links](#links), or run the [YOLOv5_FPC demo](src/yolov5_fpc_inference_demo.py).

## From Archive AI to Business Outcomes

**Archive scans → AI detection and structured data → public content service → commercial book publication → 2025 Sejong Books selection.**

The business value came from making previously buried content usable. The detection pipeline provided source material and metadata for editorial review and restoration; Chosun Ilbo's teams turned the restored cartoons into a public service, and the wider project also produced a book for the retail market. I led the AI and data workflow and contributed deep learning technology development to the book.

| Business outcome | Evidence |
| --- | --- |
| A public service built from archive content | Chosun Ilbo News Library released **744 restored installments** of *Meongteongguri*; [external reporting](https://www.journalist.or.kr/news/article.html?no=56909) describes the handoff from deep-learning extraction to service development. |
| A commercial publishing product | *Meongteongguri* was published by **The Soup (더숲)** on **December 31, 2024**; see the [book listing](https://www.yes24.com/product/goods/136557329) for publication details. My credited role in the book is **Deep Learning Technology Development**. |
| Recognition and a route to library distribution | The book appears in the [official 2025 Sejong Books General Reading selection](https://kpipa.or.kr/p/g1_2/1976?page=1&sca=%EA%B2%B0%EA%B3%BC%EA%B3%B5%EA%B3%A0), in **History / Geography / Tourism**. The program supports purchases and distribution of selected books to libraries. |

[See the service screenshots, publication material, and official Sejong Books selection evidence below.](#publication-and-business-impact)

## 日本語概要

**第一著者として**、国際データサイエンス分野の英文学術誌（ESCI・Scopus収録）に論文が掲載され、大手メディア企業との産学連携プロジェクトを通じて、AIモデル開発、朝鮮日報ニュースライブラリにおける漫画公開サービスの構築、さらに書籍出版およびIPビジネスへと展開した、実ビジネス直結型のAIデータサイエンスプロジェクトです。  
KAISTとChosun Ilbo Media InstituteによるR&D産学連携プロジェクトとして、大規模な新聞アーカイブに埋もれた四コマ漫画を自動検出・構造化し、検索可能なデータ資産として活用できるAIデータサイエンス基盤を構築しました。  
本プロジェクトでは、課題定義からデータ収集、ラベリング、AIモデル学習、既存のYOLOv5をファインチューニングした四コマ漫画検出特化型YOLOv5_FPCモデルの開発、AIモデル評価、大規模推論、データベース構築、公開サービス実装まで、AIワークフロー全体を主導して設計・実装しました。

![Published paper title page](assets/paper-title.png)

**Paper Link:** [Journal of Open Humanities Data - Automatic Detection of Four-Panel Cartoon in Large-Scale Korean Digitized Newspapers using Deep Learning](https://openhumanitiesdata.metajnl.com/articles/10.5334/johd.205)

## Project at a Glance

This repository presents a professional case study of my first-author English journal publication and the underlying R&D industry AI project conducted with Chosun Ilbo Media Institute during my master's program at KAIST.

**(2024). Automatic Detection of Four-Panel Cartoon in Large-Scale Korean Digitized Newspapers using Deep Learning. Journal of Open Humanities Data, 10:36. DOI: [10.5334/johd.205](https://doi.org/10.5334/johd.205).**

The project was conducted as an **R&D industry collaboration with Chosun Ilbo Media Institute during my master's program at KAIST**. The business challenge was driven by rising demand for cartoon content in East Asia: Chosun Ilbo wanted to explore new archive-based business and service opportunities by finding four-panel cartoons hidden inside its massive historical newspaper database, but the starting point was unclear because the target content was embedded in unstructured scanned pages and difficult to detect manually or programmatically. I owned the full workflow: clarifying the ambiguous business/research problem, collecting and labeling FPC training data, fine-tuning and evaluating YOLOv5_FPC, running large-scale detection, curating the metadata/database, building a reusable detector script, and communicating the result through a first-author publication.

| Area | Result |
| --- | --- |
| Publication | First-author English journal paper in Journal of Open Humanities Data |
| Indexing | JOHD is indexed in Web of Science Emerging Sources Citation Index (ESCI) and Scopus |
| Academic / R&D context | KAIST master's program R&D industry project |
| Industry partner | Chosun Ilbo Media Institute |
| Archive scope | 47,777 digitized Chosun Ilbo newspaper JPG images from 1920-1940 |
| Detection output | 1,040 four-panel cartoon objects in 1,035 image files |
| Model result | F1-confidence score of 0.97 at confidence threshold 0.708 |
| Business impact | Public archive service, commercial book publication with a credited contribution in deep learning technology development, and 2025 Sejong Books selection (General Reading) |

## Business-First Positioning

This project is best understood as an **ambiguous-business-problem-to-deliverable AI case study**. The starting point was not a clean benchmark dataset or a predefined Kaggle-style task. It was a broad industry problem: growing demand for cartoon content created a new business opportunity, but the valuable content was buried inside a large legacy media archive. The challenge was how to extract hidden value from that archive, reduce manual discovery cost, convert unstructured newspaper images into a searchable data asset, and create new public archive service value.

I structured the business problem into sequential delivery workstreams: business problem framing, archive source-data extraction, labeled dataset construction, object detection model adaptation, AI model evaluation, large-scale inference, detected-result curation, reusable detector development, and publication/service handoff.

| Business Need | Delivered Outcome |
| --- | --- |
| Find four-panel cartoons for new archive-based business value | YOLOv5_FPC detector applied to 47,777 newspaper images |
| Reduce manual search and curation effort | Automated detection plus URL-based result files |
| Turn unstructured images into reusable data | Curated metadata/database and public datasets |
| Create public-facing archive service and IP business value | Results connected to Chosun Ilbo News Library service and downstream book publication |

## Why This Project Matters

Historical newspaper archives contain valuable visual materials, but they are difficult to search, reuse, or monetize as content assets when the content is locked inside scanned image pages. In this project, the target object was the Korean four-panel cartoon (FPC), especially the "Meongteongguri" series in Chosun Ilbo's digitized archive.

The practical challenge was not just training a model. The real problem was building a pipeline that could transform unstructured archive images into structured, searchable cultural data.

![47,777 archive images collected from Chosun Ilbo News Library](assets/archive-scale-47777-images.jpg)

## My role and contributions

I led the technical and analytical work across the full lifecycle:

- Defined the detection problem with the research and industry context.
- Collected and reviewed training data for four-panel cartoon detection.
- Built bounding-box labels and prepared YOLO-format datasets.
- Collected and analyzed large-scale Chosun Ilbo archive image metadata.
- Fine-tuned YOLOv5 for FPC-specific object detection.
- Evaluated model behavior using precision, recall, mAP, loss curves, and F1-confidence.
- Ran batch detection over 47,777 historical newspaper images.
- Curated detected results into a metadata/database format.
- Contributed writing, methodology, software, formal analysis, visualization, and review/editing as first author.
- Helped turn research output into reusable public data and visible archive-service impact.

> **担当範囲:** 曖昧なビジネス課題の具体化、学習データ作成、ラベリング、YOLOv5 fine-tuning、AIモデル評価、大規模検出、メタデータ/DB構築、検出スクリプト開発、論文執筆・可視化までを一貫して担当しました。

![Author contribution statement](assets/author-contribution.png)

## Delivery flow

<img src="assets/system-workflow.svg" alt="YOLOv5_FPC workflow from archive image collection to detector, curated data, publication, and business impact" width="100%">

## Technical Challenge

The initial YOLOv5 model was trained on general-purpose COCO categories. It did not understand the target object and produced irrelevant detections on historical newspaper pages.

![Initial YOLOv5 failure on historical newspaper page](assets/baseline-yolov5-failure.jpg)

To solve this, I fine-tuned the YOLOv5 model on the FPC training dataset I collected, developing the **YOLOv5_FPC model** for four-panel cartoon detection. The model needed to handle:

- Degraded historical scans.
- Dense Korean/Japanese text layouts.
- Small cartoon objects embedded inside full newspaper pages.
- Different FPC layouts such as 4x1 and 2x2.
- Large-scale detection where manual review alone would be costly.

> **技術課題:** 一般的なCOCO事前学習モデルでは検出できない対象に対して、自ら収集したFPC学習データを用いてYOLOv5をfine-tuningし、YOLOv5_FPCモデルを開発しました。

## Model Development and Evaluation

The YOLOv5_FPC model was developed by fine-tuning YOLOv5 with a self-collected FPC training dataset split into training, validation, and testing sets. The paper reports a split of **113 training images**, **24 validation images**, and **24 testing images**.

The training curves showed improved localization, objectness, and classification behavior over 200 epochs.

![Training and validation metrics](assets/training-metrics.png)

The fine-tuned AI model achieved a strong F1-confidence result:

- **F1-score:** 0.97
- **Confidence threshold:** 0.708
- **Classes:** 4x1 and 2x2 four-panel cartoon categories

The mathematical foundation of the model evaluation, including the YOLO-family loss objective, notation, precision, recall, and F1-score formulas, is documented in [AI Model Evaluation](docs/model-evaluation.md#mathematical-foundation).

![F1-confidence curve](assets/f1-confidence.png)

The following representative detection result shows the fine-tuned YOLOv5_FPC model detecting both 4x1 and 2x2 FPC layouts on a full historical newspaper page.

> **評価観点:** 数値指標だけでなく、実際の新聞紙面上で対象物を正しく局所化できるかを確認しました。

![Representative YOLOv5_FPC detection result](assets/representative-fpc-detection-result.png)

The detector also handled damaged or partially missing historical newspaper pages, which was important for real archive data rather than clean benchmark images.

![YOLOv5_FPC detection on a damaged historical newspaper page](assets/damaged-newspaper-fpc-detection-result.png)

## Data and Database Curation

The data work had two separate stages: first, building the source archive image collection; second, curating the model-detected FPC results.

At the beginning of the project, I extracted and organized the source metadata and image URLs used to collect the **47,777 JPG files** from the Chosun Ilbo News Library. This spreadsheet represents the input archive collection stage, not the final detection result.

> **データ基盤:** 47,777件の画像URLとメタデータを整理し、大規模推論に利用できる入力データ基盤を構築しました。

![Source metadata used to collect 47,777 archive JPG files](assets/metadata-database.jpg)

After model evaluation, I applied the detector to the archive at scale. The pipeline identified **1,040 FPC objects** in **1,035 files**, and the detected outputs were curated into result files with direct URLs to the discovered FPC-containing newspaper images.

> **成果データ:** 検出結果はURL付きの結果ファイルとして整理し、研究者やサービス側が再利用できる形にしました。

![Detected FPC URL result file](assets/detected-fpc-url-results.png)

## Public YOLOv5_FPC Detector Script

As part of the paper, I also developed a **YOLOv5_FPC Detector script on Google Colab** so that other users could upload local image ZIP files and detect four-panel cartoons without setting up a local GPU environment.

The script installs YOLOv5 dependencies, downloads the trained YOLOv5_FPC weights, accepts a ZIP file upload, runs detection, saves label outputs, packages the detected images, and returns a downloadable ZIP file.

> **再利用性:** Google Colab上で動作する検出スクリプトを用意し、ローカルGPU環境がないユーザーでもFPC検出を試せるようにしました。

![Google Colab detector setup and weight download](assets/colab-detector-setup.png)

![Google Colab detector upload and inference process](assets/colab-detector-upload.png)

![Google Colab detector output packaging and download](assets/colab-detector-download.png)

## Publication and Business Impact

This project was published as a first-author paper in the **Journal of Open Humanities Data**, an English journal indexed in **ESCI** and **Scopus**. The paper and datasets make the methodology and discovered data reusable for archive data infrastructure, content/IP discovery, and large-scale document AI.

### Public Service: Turning Detected Content into a Reader Experience

AI detection and metadata curation made cartoons embedded in newspaper scans available for editorial review, restoration, and reuse. Chosun Ilbo's digital marketing and service development teams then turned the extracted material into the **News Library's public Meongteongguri service**. The service released **744 restored installments**, with modern-language explanations to make the historical content accessible to today's readers. This delivery path is documented in [reporting by the Journalists Association of Korea](https://www.journalist.or.kr/news/article.html?no=56909).

For the media partner, the pipeline created a way to reuse its existing archive as a curated reader service and as source material for publishing. My contribution was the AI and data foundation that made the content discoverable and reusable within the broader restoration and publishing effort.

![Chosun Ilbo public archive overview](assets/chosun-service-overview.jpg)

![Chosun Ilbo public archive list](assets/chosun-service-list.jpg)

![Chosun Ilbo public archive detail page](assets/chosun-service-detail.jpg)

*Website Link: [Chosun Ilbo News Library - Meongteongguri four-panel cartoons](https://archive.chosun.com/cartoon/toon_comics.html).*

### Commercial Publication: From Archive Content to a Book

The broader project also produced **the commercially published book *Meongteongguri* (멍텅구리)**, to which I contributed **deep learning technology development**. Published by **The Soup (더숲)** on **December 31, 2024**, the book is available through [retail booksellers](https://www.yes24.com/product/goods/136557329) (ISBN **9791194273080**). The connection to business is concrete: archive discovery and restoration supplied material that could be edited and packaged as a publishing product for paying readers.

The research-to-product outcome depended on collaboration: AI detection made source material discoverable, editorial restoration and interpretation made it readable, and publishing and service teams brought the content to readers.

The following publication materials show how recovered comics became a reader-facing book: product packaging, editorial features, character introductions, restored comic pages, and the connection between data analysis and the published content.

<img src="assets/meongteongguri-publication-01-book.png" alt="Publication material 1: Book packaging and publication details." width="560">

*Book packaging and publication details.*

<img src="assets/meongteongguri-publication-02-editorial-features.png" alt="Publication material 2: Editorial features: 744 restored installments with modern-language explanations and annotations." width="560">

*Editorial features: 744 restored installments with modern-language explanations and annotations.*

<img src="assets/meongteongguri-publication-03-characters.png" alt="Publication material 3: Character introductions that help readers become familiar with the comic and its recurring cast." width="560">

*Character introductions that help readers become familiar with the comic and its recurring cast.*

<img src="assets/meongteongguri-publication-04-restored-comics.png" alt="Publication material 4: Restored comic content alongside modern-language explanations (excerpt)." width="500">

*Restored comic content alongside modern-language explanations (excerpt).*

<img src="assets/meongteongguri-publication-05-data-impact.png" alt="Publication material 5: Publication material connecting analysis of 47,777 newspaper images with 744 restored installments and the resulting reading experience." width="560">

*Publication material connecting analysis of 47,777 newspaper images with 744 restored installments and the resulting reading experience.*

*Publication materials supplied by the author, presented in the supplied order.*

### Positive Reader Reception: Ratings and Reviews

Readers also responded positively to the commercially published *Meongteongguri*. The supplied screenshots from the [YES24 book page](https://www.yes24.com/product/goods/136557329) show a **9.8 / 10.0 reader rating** and selected reviews highlighting the restored cartoons' enjoyment, readability, and historical interest.

The featured comments describe the century-old cartoons as unexpectedly engaging and easy to read, appreciate the care involved in preparing the book, and highlight the pleasure of discovering the language and everyday life of the period. The longer reviews also point to the cartoons' emotional resonance and their ability to connect readers with cultural details from a century ago.

<img src="assets/meongteongguri-reader-rating-overview.png" alt="YES24 reader-rating overview for Meongteongguri showing 9.8 out of 10.0 and selected short reader comments" width="960">

*Rating overview and short reader comments, including appreciation for readability and the care behind the publication.*

<img src="assets/meongteongguri-reader-review-resonance.png" alt="YES24 reader review titled Four-panel cartoons that leave a deep impression, dated December 23, 2024, with a five-star rating" width="960">

*A five-star review titled "Four-panel cartoons that leave a deep impression" (December 23, 2024). The reader describes enjoying the book after initially purchasing it as a collectible restoration of century-old cartoons.*

<img src="assets/meongteongguri-reader-review-historical-life.png" alt="YES24 reader review about enjoying the language and everyday life of a century ago, dated January 10, 2025, with a five-star rating" width="960">

*A five-star review highlighting the pleasure of discovering the language and everyday life of a century ago (January 10, 2025), including historical expressions encountered through the cartoons.*

These reader responses add a public-facing dimension to the project's business impact: recovered archive material became a published product that contemporary readers could discover, enjoy, and engage with. They provide qualitative evidence of reader interest alongside the project's technical outputs, public archive service, and commercial publication.

*Source: YES24; screenshots supplied by the author. The rating reflects the supplied screenshot, and the reviews are selected examples of reader feedback.*

### 2025 Sejong Books Selection

***Meongteongguri* was selected for the 2025 Sejong Books program, General Reading category (History / Geography / Tourism).** The title, ISBN, publisher, and publication credits appear in the list attached to the [official selection announcement](https://kpipa.or.kr/p/g1_2/1976?page=1&sca=%EA%B2%B0%EA%B3%BC%EA%B3%B5%EA%B3%A0).

![Official 2025 Sejong Books General Reading selection list, page 7, highlighting Meongteongguri in History / Geography / Tourism with ISBN 9791194273080, The Soup publisher, and publication details](assets/meongteongguri-sejong-books-2025.png)

*Official selection list, page 7, History / Geography / Tourism, entry 14. The highlighted row identifies the book, publisher, ISBN, and publication credits.*

**What is Sejong Books?** It is a Korean national publishing-support program run by the **Publication Industry Promotion Agency of Korea (KPIPA)**. Expert reviewers select books, and the program supports their purchase and distribution to libraries and other reading institutions. For this project, selection adds external recognition and a route to institutional readership to an already published product. [KPIPA explains the program and distribution process in its 2025 announcement.](https://www.kpipa.or.kr/p/g1_5/971?page=1&sod=desc&sop=and&sst=wr_datetime)

> **ビジネスインパクト:** AIによる資料発掘とデータ整備が、公開アーカイブサービス、書籍の商業出版（私の担当はディープラーニング技術開発）、2025年「世宗図書（セジョン図書）」教養部門への選定へとつながりました。

## Public Data and Copyright Note

This repository is a public technical case study built from already published research outputs, public service screenshots, and publicly accessible references. It does **not** redistribute a private source archive dump, proprietary internal materials, or unpublished collaboration files.

The research was conducted as a KAIST master's R&D industry project with Chosun Ilbo Media Institute, and the relevant publication, dataset references, and public archive service are already available online. The repository focuses on explaining my role, methodology, evaluation, and impact for public technical documentation.

> **日本語要約:** 本リポジトリは、公開済みの論文、公開データセット参照、公開サービス画面に基づく技術ケーススタディです。非公開の原本アーカイブ、内部資料、未公開の協業ファイルは再配布していません。

## Links

- Paper: [Journal of Open Humanities Data article](https://openhumanitiesdata.metajnl.com/articles/10.5334/johd.205)
- Journal indexing: [JOHD About page](https://openhumanitiesdata.metajnl.com/about)
- Public service: [Chosun Ilbo News Library - Meongteongguri four-panel cartoons](https://archive.chosun.com/cartoon/toon_comics.html)
- Media coverage: [Journalists Association of Korea article](https://www.journalist.or.kr/news/article.html?no=56909)
- Commercial book: [Meongteongguri — publication details](https://www.yes24.com/product/goods/136557329)
- 2025 Sejong Books selection: [KPIPA General Reading selection announcement and title list](https://kpipa.or.kr/p/g1_2/1976?page=1&sca=%EA%B2%B0%EA%B3%BC%EA%B3%B5%EA%B3%A0)
- About Sejong Books: [KPIPA's 2025 program and distribution announcement](https://www.kpipa.or.kr/p/g1_5/971?page=1&sod=desc&sop=and&sst=wr_datetime)
- Metadata dataset DOI: [10.7910/DVN/DFVZWE](https://doi.org/10.7910/DVN/DFVZWE)
- Extracted FPC dataset DOI: [10.7910/DVN/KTF1HP](https://doi.org/10.7910/DVN/KTF1HP)

## Detailed Documentation

- [Case study](docs/case-study.md)
- [Methodology](docs/methodology.md)
- [Model evaluation](docs/model-evaluation.md)
- [Publication and business impact](docs/publication-and-impact.md)

## Japanese Summary

Japanese version: [japanese-readme.md](japanese-readme.md).

## Personal Reflection and Acknowledgments

Seeing readers enjoy comics made accessible through this project was especially rewarding. It gave me a sense of pride and purpose to see data science and AI contribute to something people could read, enjoy, and connect with. The experience strengthened my motivation to turn technical work into meaningful content experiences and practical business value.

I am grateful to my KAIST advisors and research collaborators, colleagues at Chosun Ilbo Media Institute, and the editorial, publishing, and service teams who contributed to the project. Their expertise and collaboration made it possible to connect research with a public service, a published book, and positive reader experiences. This project taught me the value of communicating across disciplines and working toward a shared goal.
