[[지원하는 사이트|Home#%EC%A7%80%EC%9B%90%ED%95%98%EB%8A%94-%EC%82%AC%EC%9D%B4%ED%8A%B8]]에서 이미지를 클릭했을 시, 스크립트가 작동해 이미지의 메타데이터를 읽습니다.

***

### 메타데이터에서 AI 생성 파라미터를 확인했을 시
![wiki_0_exifresult](https://github.com/nyqui/AI-Image-EXIF-Viewer/assets/67160376/14cf1bdf-e12e-4e8c-a789-e1560d674a57)

요약 팝업에서는 프롬프트, 네거티브 프롬프트, 샘플러, 사용 모델 등의 주요 파라미터를 요약하여 보여줍니다.

`Infer...` 항목은 이미지 생성에 쓰인 주요 기능과 (T2I인가? I2I인가? Hires. fix가 쓰였나?) 널리 쓰이는 확장기능들을 한눈에 보여줍니다.

인식 가능한 확장기능:

* [ControlNet](https://github.com/lllyasviel/ControlNet)
* [sd-webui-additional-networks](https://github.com/kohya-ss/sd-webui-additional-networks)
* [a1111-sd-webui-lycoris](https://github.com/KohakuBlueleaf/a1111-sd-webui-lycoris)
* [sd-dynamic-thresholding](https://github.com/mcmonkeyprojects/sd-dynamic-thresholding)
* [sd-webui-llul](https://github.com/hnmr293/sd-webui-llul)
* [sd-webui-cutoff](https://github.com/hnmr293/sd-webui-cutoff)
* [multidiffusion-upscaler-for-automatic1111](https://github.com/pkuliyi2015/multidiffusion-upscaler-for-automatic1111)
* [adetailer](https://github.com/Bing-su/adetailer)

이들의 사용값이나 기타 확장기능의 정보는 `Raw Metadata`에서 직접 참고해야 합니다.

***

### 메타데이터에서 파라미터가 없다면?

[[외부 서비스를 통해 이미지와 연관성이 있는 프롬프트 제안]] 페이지를 참조하세요.