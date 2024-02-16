# 1. 개요
KT사내 임직원의 Generative AI의 쉽고 빠른 사용 및 활용도를 높이기 위해, KT 초거대AI 믿:음을 포함한 다양한 KT AI 솔루션 및 서비스의 사용가이드와 고려할 사항을 제공합니다.<br/><br/>

# 2. 기술 소개
## 초거대 AI(Large AI)란 무엇인가요?
딥러닝 알고리즘 기반 대규모 데이터를 사전 학습하여 다양한 작업에 활용할 수 있는 AI 모델입니다. 목적에 따라 별도로 데이터 수집/학습이 필요한 기존 AI의 한계점을 보완해 시간과 비용을 단축시킬 뿐만 아니라, 적은 양의 예제와 데이터만으로 더욱 복잡하고 광범위한 서비스에 활용할 수 있습니다. 생성형 AI는 챗봇, 미디어 생성, 제품 개발과 설계 등 다양한 목적을 위해 사용될 수 있습니다.<br/><br/>

## KT 초거대 AI 믿:음이란 무엇인가요?
KT의 초거대 AI 모델인 &#39;믿:음&rsquo;은 대규모 데이터를 사전 학습하여 다양한 작업에 활용할 수 있는 AI 모델입니다. 이 모델은 고객의 생각과 감성을 이해하고, 기억하며, 공감하고 표현하기 위한 AI를 지향하고 있습니다. 믿:음은 대화형 인공지능 서비스의 한계점을 보완해 금융/공공 등 기업의 니즈에 맞는 초거대 AI 서비스를 제공합니다.<br/>

1. **[KT 믿:음 기술의 특장점은 무엇인가요?](https://genielabs.ai/midm/about)**
2. **[KT 믿:음 소개자료가 있나요?](https://genielabs.ai/board/dtl?boardSeq=4&postSeq=330)**<br/><br/>

## KT AI 확산 지원 플랫폼
1. **대화형 플랫폼 2종**

|플랫폼|설명|모델 종류|활용|비고/운영정책|문의 / 연락처|
|:---|:---|:---|:---|:---|:---|
|**KT GenieLabs > Playground**|. 대화형|. 7B-MTFT 모델|. KT 믿:음 체험 및 사용|. 4월 오픈예정|[FAQ](https://genielabs.ai/board/list?boardSeq=13)<br/>[genielabs@kt.com](mailto:genielabs@kt.com)|
|[**KT Gen.AIDU portal**](https://genai.kt.co.kr/gen-ai/new)|. 대화형 AI<br/>. KT임직원 전용<br/>. 타사의 Gen.AI 모델을 사용해 볼 수 있는 포털|. GPT3.5<br/><br/>. GPT4.0, Bard,<br/>Imagen (3종 오픈예정*)|. 멀티LLM기본대화<br/>. 이미지생성 PDF 임베딩 기반 QA|. KT사내망에서 사용가능|[Q&A](https://aidu.kt.co.kr/board/faq/list/)|</font>  
* GPT4.0, Bard, Imagen 3종은 전사 MS/Google 상품 라이선스 협력 후에 오픈 일정 확정 가능 (3월 이후 예상)
<br/>

2. **개발용 플랫폼 4종**

|플랫폼|설명|모델 종류|활용|비고/운영정책|문의 / 연락처|
|:---|:---|:---|:---|:---|:---|
|**KT 믿:음 Gen.AIDU labs**|. AI개발 환경<br/>. Azure OpenAI 기반<br/>. KT임직원 전용|. GPT3.5|. MS Azure의 Open API 신청<br/>. [AIDU](https://aidu.kt.co.kr/main) 및 [APPDU](https://appdu.kt.co.kr/)에서 개발/연동 가능|. KT사내망에서 사용가능<br/>. 권한 승인필요|[genai@kt.com](mailto:genai@kt.com)
|**[KT GenieLabs ><br/> KT GenieDeveloper](https://genielabs.ai/developer/main)**|. AI API 및 솔루션 개발(Developer Console)<br/>. DemoBuilder로 nocode 기반 데모제작가능(24’ 2Q)|. AI API 29종|. KT AI API 신청하여 개발에 활용<br/>. 노코드 기반 AI API를 활용한 간단한 데모 개발|. API 권한 승인필요<br/>. 사외이용가능|[FAQ](https://genielabs.ai/board/list?boardSeq=13)<br/>[genielabs@kt.com](mailto:genielabs@kt.com)|
|[**KT 믿:음 LTES**](https://aiapi.genielabs.ai/lets-kit/login/form.do;jsessionid=11BD406D29E693FBACB181AF6D9AA08F)|. 믿:음 기반의 개발 환경 제공|. 믿:음 7B|. 파인튜닝을 통한 데이터 정제 구축<br/>. 모델 학습/ 평가, 서비스 배포|. 지니랩스 계정사용<br/>. 외부망,외부PC 사용권장|[jonghyuck.yoon@algograp.com](mailto:jonghyuck.yoon@algograp.com)|
|[**KT 믿:음 Studio**](https://midm.kt.com/account?returnPath=studio)|. 믿:음 B2B용 개발/상용 플랫폼|. 믿:음 7B|. 개발된 AI 솔루션 상용화 배포|. TBD (별도문의)|[genielabs@kt.com](mailto:genielabs@kt.com)

<br/>
<br/>

# 3. 대화형 AI 사용해보기
1. **[KT 믿:음 Gen.AIDU portal](https://github.com/ktaisolution/aigen/wiki/KT%EC%82%AC%EB%82%B4-Gen-AI-%EC%82%AC%EC%9A%A9%EA%B0%80%EC%9D%B4%EB%93%9C#kt-%EB%AF%BF%EC%9D%8C-genaidu-portal%EC%9D%B4%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94)** : **사용 가능 모델 GPT3.5 / GPT 4.0 /Bard /Imagen**
2. **[KT 믿:음 Playground](https://github.com/ktaisolution/aigen/wiki/KT%EC%82%AC%EB%82%B4-Gen-AI-%EC%82%AC%EC%9A%A9%EA%B0%80%EC%9D%B4%EB%93%9C#kt-%EB%AF%BF%EC%9D%8C-playground%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94)** : **사용 가능 모델 Mi:dm-bitext-S-7B-inst 모델<br/><br/>**

## KT 믿:음 Gen.AIDU portal이란 무엇인가요?

KT 임직원 전용 ChatGPT 및 ChatPDF 같은 생성형 AI 대화 인터페이스로 기업/개인 정보가 외부로 유출될 위험이 없는 안전한 생성형 AI 대화 인터페이스입니다.

1. **[KT 믿:음 Gen.AIDU portal](https://genai.kt.co.kr/gen-ai/new)**<br/>

2. **주요기능**
    - 사내 업무를 위한 다양한 질문에 신속하고 정확하게 답변합니다.
    - 빠른 속도로 다양한 이미지를 직접 만들 수 있습니다.
    - 본인이 업로드한 PDF 문서의 내용을 검색하고 PDF 문서를 조직내 공유할 수 있습니다.

3. **특징**

    - **보안성**  
      Gen.AIDU portal은 임직원 전용 생성형 AI 대화 인터페이스로 기업의 정보를 보호하기 위해 외부로 유출되지 않는 안전한 환경을 구축하고 있습니다.
    - **사용자 친화적 인터페이스**      
      ChatGPT, ChatPDF 와 같이, 생성형AI를 활용하던 기존의 친숙한 방식으로 업무에 활용할 수 있도록 사용자에게 익숙한 UI/UX를 제공하고 있습니다.
    - **Multi GPT**  
      GPT4.0, GPT3.5, VertextAI와 같은 다양한 생성형 AI LLM 모델을 제공하여 사용자들이 다양한 옵션 중에서 선택할 수 있도록 하였습니다. 이를 통해 실제 대화, 문서 생성 및 다른 자연어 처리 작업에 맞는 최적의 AI 모델을 사용할 수 있습니다.

4. **사용 가이드**

    - **환경 세팅**  
      브라우저에서 [https://genai.kt.co.kr](https://genai.kt.co.kr/) 에 접속하세요. (Edge 권장) 또는 Kate의 GEN.AIDU 서비스 링크로 접속하세요.
    - **접속하기**  
      Kate에서 사용하는 사번/비번을 입력하세요.
    - **모델을 선택하여 대화하기**
        - 모델선택: GPT4.0, GPT3.5, Bard, Imagen 중 하나를 선택하세요.
        - 대화입력: 채팅창을 통해 질문하고 답변을 확인하세요.


<br/>
<br/>

## KT 믿:음 Playground란 무엇인가요?

Playground는 KT 초거대 AI 믿:음을 사용해보고, 모델 개선에 대한 피드백을 받는 공간으로 2024년 4월 오픈 예정입니다. 조금만 기다려주세요.

<br/> 
<br/>

# 4. 직접 AI 개발하기
1. **[Gen.AIDU Labs](https://github.com/ktaisolution/aigen/wiki/KT%EC%82%AC%EB%82%B4-Gen-AI-%EC%82%AC%EC%9A%A9%EA%B0%80%EC%9D%B4%EB%93%9C#kt-%EB%AF%BF%EC%9D%8C-genaidu-labs%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94)** : **사용 가능 모델 GPT3.5**       
2. **[KT GenieDeveloper](https://github.com/ktaisolution/aigen/wiki/KT%EC%82%AC%EB%82%B4-Gen-AI-%EC%82%AC%EC%9A%A9%EA%B0%80%EC%9D%B4%EB%93%9C#kt-geniedeveloper%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94-kt-genielabs--kt-geniedeveloper)**: **사용 가능 모델 AI API**      
3. **[KT 믿:음 LETS](https://github.com/ktaisolution/aigen/wiki/KT%EC%82%AC%EB%82%B4-Gen-AI-%EC%82%AC%EC%9A%A9%EA%B0%80%EC%9D%B4%EB%93%9C#kt-%EB%AF%BF%EC%9D%8C-lets%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80%EC%9A%94)**: **사용 가능 모델 믿:음 + 파인튜닝<br/><br/>**

## KT 믿:음 Gen.AIDU Labs란 무엇인가요?

KT 임직원 전용 Multi LLM 개발도구로 기업/개인 정보가 외부로 유출되거나 모델학습에 재활용될 위험이 없는 안전한 생성형 AI 개발 환경입니다. AIDU 사이트에 접속하여 Gen.AIDU Labs 프로젝트 그룹을 선택하여 사용합니다. (승인 등록된 프로젝트 그룹 멤버만 접속 가능합니다.)<br/>

1. **[KT 믿:음 Gen.AIDU Labs](https://kt-aoai-apim.developer.azure-api.net/)**<br/>

2. **주요기능**
    - Azure Open AI API를 이용해서 말 만들기를 할 수 있습니다.   
      Azure OpenAI 의 gpt-3.5-turbo 기반으로 문서, 채팅 그리고 기타 텍스트 데이터를 빠르게 처리합니다.
    - PDF 문서를 이해하고 문서 내 검색을 할 수 있습니다.  
      Azure OpenAI 의 text-embedding-ada-002 기반으로 PDF 문서를 임베딩 하여 질문과 유사한 답변을 만들 수 있습니다.

3. **특징**
    - **보안성**  
      발급되는 키는 Gen.AIDU Studio에서만 사용 가능합니다. Local PC 또는 외부 접속은 허용되지 않습니다. 또한, PDF 임베딩의 경우에도 원본 문서는 Gen.AIDU Studio 내에서만 보관됩니다.
    - **사용자 친화적 인터페이스**   
      AIDU를 통해 개발했던 사용자 경험을 유지하기 위해 동일한 Jupyter Notebook IDE를 제공합니다. AzureChatOpenAI, OpenAIEmbeddings, openai, LLMChain, PromptTemplate 등 생성형AI 활용 개발을 위한 다양한 라이브러리가 내장되어 별도 설치 없이 사용하실 수 있습니다.

4. **안내**  
   Gen AI 사무국에 신청한 상품등급에 따라 키의 사용 기간이 제한됩니다.  
   Entry (1개월), Basic (3개월), Special (6개월) 신청하신 등급에 따라 GEN.AIDU Labs에서만 사용하실 키가 발급/유지됩니다. 기간만료시 재신청하세요.  
   (to GEN.AI사무국: [genai@kt.com](mailto:genai@kt.com))<br/>


5. **[사용 가이드](https://aidu.kt.co.kr/genai_manual/index.html)**<br/><br/>

## KT GenieDeveloper란 무엇인가요? (KT GenieLabs > KT GenieDeveloper)

Voice AI(음성) , NLP AI (자연어처리), Vision AI(이미지,영상처리),Industry AI(산업용), Network AI(운용관련)를 API로 서비스 합니다. AI 모델 및 솔루션을 개발하기 위한 API, Data, Developer Console 메뉴들이 있으며 직관적인 콘텐츠 조회/사용이 가능합니다.<br/>

1. **[KT GenieDeveloper](https://genielabs.ai/developer/main)**<br/>

2. **주요기능**
    - [API](https://genielabs.ai/developer/api) : 신청 및 개발을 통한 활용이 가능합니다.
    - [Data](https://genielabs.ai/developer/data/explore) : KT 프로젝트로부터 수집한 다양한 AI 데이터를 제공합니다.
    - [Developer Console](https://genielabs.ai/developer/console/dashboard) : API 등록 및 발급 받은 Key 현황을 한눈에 확인할 수 있습니다.

3. **[AI API 공통 개발가이드](https://github.com/ktgenielabs/guide/wiki#ai-api-%EA%B3%B5%ED%86%B5-%EA%B0%80%EC%9D%B4%EB%93%9C)**<br/><br/>

## KT 믿:음 LETS란 무엇인가요?


믿:음을 활용하여 개발을 지원하는 플랫폼 입니다. LETS(Language Experiment Tool Suite)는 고객이 원하는 맞춤형 NLP 서비스 제작에 필요한 기능을 제공합니다. 엔진 개발없이 DATA만 넣어 NLU 모델을 학습하여 3rd party 맞춤형 Custom NLU API를 자동구축 합니다.<br/>

1. **[KT 믿:음 LETS](https://aiapi.genielabs.ai/lets-kit/login/form.do)**
2. **주요기능**

    - **데이터 구축**  
      Word cloud 분포, 클래스별 데이터 분포 분석 및 데이터 분석/정제에 필요한 시각화 도구를 제공합니다.
    - **모델학습/평가** <br>
      모델(엔진)과 학습데이터, 학습 파라미터를 조합하여 학습 실험을 진행할 수 있습니다.  
      학습결과에 대한 평가 비교 시각화 도구 제공합니다.
    - **서비스배포**   
      학습된 모델을 서비스배포 외부연동까지 추가 절차 없이 진행합니다.

3. **[사용 가이드](https://github.com/ktgenielabs/guide/wiki/LETS%20%EA%B0%80%EC%9D%B4%EB%93%9C)**

<br/> 
<br/>

# 5. 서비스 상용 배포하기
- **[KT 믿:음 이용신청](https://midm.kt.com/portal/waitlist)**<br/><br/>

<br/> 
<br/>

# 6. KT AI 윤리준칙
- **[AI 윤리준칙](https://midm.kt.com/portal/aiRules)**  
  KT는 인간존엄성/공공성 증진이라는 기본가치 아래, 3대 추진방향과 6대 실행원칙을 준수합니다.<br/>
- **3대 추진방향**
    - **목적성** <br> AI는 인간의 윤택한 삶과 산업진흥에 기여하며 미래세대를 위한 방향으로 개발 및 활용됩니다.
    - **책임성** <br> AI기반 기술과 서비스가 사회 전반에 바른 영향력을 행사하도록 노력하고 사회적 윤리 및 관련 법령을 철저히 준수합니다.
    - **다양성 존중** <br> 인간 중심 가치의 보장을 위한 책임을 인식하며 AI를 통해 불공정한 편견을 조장하거나 사회적 차별이 발생하지 않도록 경계합니다.<br/>

- **6대 실행원칙**
    - **공공성** <br>누구나 쉽게 접근하고 그 혜택을 누리는 AI를 만들기 위해 노력합니다.
    - **통제성** <br>안전하고 신뢰 가능하도록 설계하고 이상징후 발생시 즉각 대응할 수 있도록 철저한 대비 체계를 마련합니다.
    - **투명성** <br>AI를 통해 수집, 분석된 정보가 훼손&middot;변질되는 일이 없도록 철저히 관리합니다.
    - **개인정보보호 원칙** <br>안전하고 신뢰 가능한 AI를 위하여 사용자에게 AI의 개발 및 이용 과정에 대하여 합리적인 수준으로 설명할 수 있도록 노력합니다.
    - **데이터관리 원칙** <br>AI 서비스에서 활용되는 학습 데이터와 개인 정보가 각 목적에 부합되도록 활용하고, 목적 외 용도로 활용하지 않습니다.
    - **안전성** <br>AI 서비스를 제공할 때, 사용자가 AI와 상호작용하고 있음을 사전에 고지합니다.

<br/>
<br/>  

# 7. 자주 묻는 질문
**1. 믿:음 파인튜닝 기능을 제공하나요?**
+ 믿음은 3B, 7B 모델을 LETS에서 파인튜닝하여 사용 가능합니다.  
  <br>

**2. GPT 파인튜닝 기능을 제공하나요?**
+ GPT는 현재 파인튜닝까지는 제공되지 않습니다. '24년 MS Azure와 추가 계약 시 포함 여부 검토 중입니다.  
  <br>

**3. 챗봇을 만들고 싶은데 어떻게 해야하나요?**
+ 현재 RAG 기반의 문서 QA를 제공하는 챗봇은 GPT를 통해 쉽게 구현해볼 수 있습니다.<br>다만, 성능이 만족할만하지 않아 파인튜닝이 필요할 경우 LETS에서 믿음으로 파인튜닝을 해보시길 바라며,<br>LETS에서 RAG 구조는 1Q내로 지원될 예정입니다.  
  <br>

**4. GPT 개발은 어디서 가능한가요?**
+ GEN.AIDU 에서 발급된 키를 활용한 App 개발은 현재 APPDU 와 AIDU 에서 가능합니다.<br> 개발 후 상용화 하기 위해서는 별도의 보안 정책에 따라 방화벽 정책 반영 후 상용화 가능합니다.

  <br>
  <br>
