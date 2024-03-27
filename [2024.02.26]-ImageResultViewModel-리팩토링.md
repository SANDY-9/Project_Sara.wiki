### [🔗 ImageResultViewModel 리팩토링](https://github.com/SANDY-9/Project_Sara/commit/8f6ef1a116bf8d216a9ac10e95f68a22ec52c993)
<br>

**AS-IS**) <br>
- ImageUri때문에 뷰모델 공유(activityViewModels())
- 억지로 뷰모델 초기화함수를 만들어야 함 : activityViewModels()로 선언하여 뷰모델의 라이프사이클과 프래그먼트들의 라이프 사이클이 맞지 않기 때문<br>

**TO-BE)** <br>
- ImageUri를 ImageUploadFragment, ImageResultFragment간 이동할 때 번들로 넘겨주어 ImageUploadFragment가 뷰모델이 필요하지 않도록 개선<br>

**EFFECT)** 
- ImageUploadViewModel을 ImageUploadFragment, ImageResultFragment가 공유하며 생긴 의존성 문제 해결

