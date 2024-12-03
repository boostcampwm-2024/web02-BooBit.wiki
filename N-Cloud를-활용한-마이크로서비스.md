**Q. 프로젝트를 소개해 주세요.** 

- [학습] 실시간 코인 거래소 Boobit [[Introduce](https://www.notion.so/Introduce-9079e586a303479d823f962389a02541?pvs=21)](https://www.notion.so/Introduce-9079e586a303479d823f962389a02541?pvs=21)
- http://boobit.xyz/http://boobit.xyz/

**Q. Ncloud에서 어떤 서비스를 활용하셨나요?**

- 전체 서비스 보기 :
    - NCloud Kubernetes
    - Ncloud Cloud Registry
    - Source Build
    - Load Balancer (Proxy, ALB)
    - Object Storage(public: 정적 파일,  private: Docker Image)
    - 

**Q. Ncloud 서비스를 어떻게 적용 하였나요?**

- Git Repository에 Git Action을 이용하여 Source Build의 빌드를 실행합니다.
- Source Build에서 빌드가 완료되면 도커 이미지를 NCR에 업로드합니다.
- NKS를 이용해서 각각의 Service나 DB 등을 Pod로 띄웁니다.
- NKS에서는 Node와 Pod를 모니터링하고 있습니다.
    - Pod에 어느정도 수준의 Resource사용량이 감지되면
    - 설정해놓은 값에 따라 Pod의 수평 확장이 이루어집니다.
    - Pod가 생성될 Node의 자원이 부족하다면 Node또한 자동확장이 이루어집니다.

![image](https://github.com/user-attachments/assets/09f29e9a-f41a-492e-b3ad-3ded35a8096a)

**Q. Ncloud 사용 중 특히 만족했던 점과, 아쉬웠던 점은 무엇인가요?**

- 처음 서비스들을 활용하는 시점에서 시나리오별 가이드가 있어서 시작하기가 수월했습니다.
- 서비스들의 이름을 GUI에서 변경할 수 없는 점이 아쉬웠습니다.
- Server의 중지 기능이 존재하지 않아서 비용 관리가 어려웠습니다.

**Q. Green Developers 프로그램 참여 소감 말씀 부탁 드립니다.** 

- N Cloud의 다양한 기능들을 경험해 볼 수 있어서 좋았습니다.
- 특히 이번 기회에 NCloud의 솔루션들을 이용해보면서 도커, 쿠버네티스를 활용하는 방법이나 로드밸런서를 직접 사용해보는 경험도 할 수 있었습니다.

**Q. 마지막 한 말씀 부탁 드립니다.**

- 국내 서비스를 목표로 하고 있다면 N Cloud의 서비스들을 적극적으로 활용해보는 것을 추천 드립니다. 많은 회사에서 A사를 통해 사용하는 대부분이 기능들이 N Cloud에도 존재하며, 국문으로 된 다양한 가이드가 있어서 새롭게 시작하는 것이 전혀 어렵지 않습니다. 
또한 사용에 어려움이 있을 때 문의를 국문으로 할 수 있으며 적극적으로 응답을 주시기 때문에 빠른 시간에 문제해결을 할 수 있었습니다.