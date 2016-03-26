<h3>Details #1 &gt; Waterfall View </h3>

<ul>
	<li>모든 HTTP 요청의 네트워크 활동을 시각화<br />
<img class="confluence-embedded-image confluence-external-resource" src="http://orm-chimera-prod.s3.amazonaws.com/1230000000545/images/hpbn_1003.png" data-image-src="http://orm-chimera-prod.s3.amazonaws.com/1230000000545/images/hpbn_1003.png">
	<ol>
		<li><strong>DNS Lookup</strong></li>
		<li><strong>Initial Connection</strong></li>
		<li><strong>SSL Negotiation</strong> = HTTPS/SPDY에만 해당</li>
		<li><strong>Time to First Byte (TTFB)</strong> = 서버가 응답을 만들어내는 시간</li>
		<li><strong>Content Download</strong> = 컨텐트의 용량과 커넥션 속도에 비례</li>
	</ol>
	</li>
	<li>페이지레벨 이벤트<br />
	<ol>
		<li><strong>Start Render</strong> = 브라우저가 스크린에 뭔가 그리기 시작한 시점 (WPT의 자체적인 측정기준)</li>
		<li><strong>msFirstPaint</strong> = 브라우저가 렌더링 시작시점에 발생시키는 이벤트</li>
		<li><strong>Dom Content Loaded</strong>
		<ul>
			<li>브라우저는 HTML을 파싱해 DOM 생성을 완료한 시점에 DomContentLoaded 이벤트를 날린다</li>
			<li>이 이벤트의 핸들러가 처리되는 구간으로, 선이 아닌 막대 형태로 그려진다</li>
		</ul>
		</li>
		<li><strong>On Load</strong>
		<ul>
			<li>최초 요청한 HTML 문서에 삽입된 모든 리소스의 다운로드가 완료된 시점에 Load 이벤트를 날린다</li>
			<li>이 이벤트의 핸들러가 처리되는 구간으로, 역시 선이 아닌 막대 형태로 그려진다.</li>
			<li>많은 웹사이트가 load 이벤트 핸들러를 중요하게 활용하기 때문에 구간이 길어질 수 있다 (<a href="http://www.webpagetest.org/result/140918_ZG_84ce32a4c8459e28eca57449fc7226d1/1/details/">▶거의 선으로 나타나는 포토앨범 모바일웹</a> vs <a href="http://www.webpagetest.org/result/140917_JF_RVG/1/details/">▶영역이 엄청 넓은 블로그 모바일웹</a>)</li>
		</ul>
		</li>
		<li><strong>Document Complete</strong>
		<ul>
			<li>onload 핸들러 처리가 완료되고 실질적으로 브라우저가 로드 이벤트를 날리는 시점.</li>
			<li>부가적인 컨텐트의 다운로드를 지연시켰다가 이 이벤트를 탐지해 트리거하는 경우, 이 선 뒤로 다수의 요청건이 일제히 발생하는 걸 볼 수 있다.</li>
			<li>이런 작업을 별도로 하지 않았다면 DocumentComplete와 FullyLoaded가 거의 비슷하다 (<a href="http://www.webpagetest.org/result/140917_G3_S5K/1/details/">▶스타캐스트</a>)<br />
이 경우에도 DocumentComplete 이후 요청건이 발생하는데 이것은 브라우저의 자체 성능최적화에 의한 지연 <br />
(바로가기 아이콘 이미지 등은 head 태그 안에 존재하지만 모던 브라우저들은 DocumentComplete 이후에 다운로드한다) </li>
		</ul>
		</li>
	</ol>
	</li>
	<li>하이라이트<br />
	<ol>
		<li>4xx+ (빨간색) - 주로 <strong>404</strong> 또는 <strong>500</strong> 에러</li>
		<li>3xx (노란색)
		<ul>
			<li><strong>301</strong>, <strong>302</strong> (리다이렉트) - 브라우저가 동일한 요청을 반복 전송하기 때문에 로딩시간이 지연됨</li>
			<li><strong>304</strong> (Not Modified) - 해당 리소스를 캐시에서 찾을 수 있지만 만료시점에 대한 정보가 없어서 요청을 전송한 경우.<br />
body 전체를 다시 다운로드하는 것보다는 낫지만 캐시 수명정보를 명확히 지정해 애초에 요청이 발생하지 않게 해야 한다 </li>
		</ul>
		</li>
	</ol>
	</li>
	<li>다이어그램의 전체적인 형태 (기울기)
	<ul>
		<li>요청의 시작점을 이은 선이 수직선에 가까울수록 좋다 (브라우저가 병렬처리하는 양이 많다는 뜻)</li>
		<li><a href="http://www.webpagetest.org/result/140918_ZG_84ce32a4c8459e28eca57449fc7226d1/1/details/">▶수직선에 가까운 '전체사진'</a> vs <a href="http://www.webpagetest.org/result/140918_8M_41e2a99ef240da56a845797c13af87f4/1/details/">▶수평선이 나타나는 '사진검색'</a></li>
		<li>딴 건 몰라도 핵심 리소스들(critical path)만큼은 수직선이 되도록 만들어야 한다</li>
		<li>다이어그램 이미지가 기본값인 width=930px로 생성되므로 시간축에 유의할 것 (<a href="http://www.webpagetest.org/result/140917_JF_RVG/1/details/">▶블로그 모바일웹 (FullyLoaded 2.322s)</a> vs <a href="http://www.webpagetest.org/result/140918_YZ_5481a3a9ed9fd2e07281fc79ff8beb8b/1/details/">▶포토앨범 PC웹 (FullyLoaded 9.965s)</a>)</li>
		<li>실제로 테스트를 2건 이상 비교하고 싶을 때, WPT 비교도구를 사용하면 시간축을 맞춰준다 <a href="http://www.webpagetest.org/video/compare.php?tests=140917_JF_RVG,140918_YZ_5481a3a9ed9fd2e07281fc79ff8beb8b">▶비교</a></li>
	</ul>
	</li>
	<li>Capture Dev Tools Timeline
	<ul>
		<li>테스트 실행브라우저를 크롬으로 선택한 경우 크롬 개발자도구의 Timeline 로그를 캡처할 수 있다.</li>
		<li>Timeline 뷰 보는 방법은 <a href="https://developer.chrome.com/devtools/docs/timeline">Performance profiling with the Timeline</a> 참고. 기본적인 컬러코드는 다음과 같다<br />
<img class="confluence-embedded-image confluence-external-resource" src="https://developer.chrome.com/devtools/docs/timeline-images/image01.png" data-image-src="https://developer.chrome.com/devtools/docs/timeline-images/image01.png"></li>
	</ul>
	</li>
	<li>Waterfall View 편집
	<ul>
		<li><a class="external-link" href="http://www.webpagetest.org/customWaterfall.php" rel="nofollow">http://www.webpagetest.org/customWaterfall.php</a> 에서 전체 다이어그램의 크기, 컬러코드를 변경하거나 일부구간만 잘라내는 등의 편집기능을 사용할 수 있다.</li>
	</ul>
	</li>
</ul>


<h3>Details #2 &gt; Connection View </h3>
<ul>
	<li>모든 요청을 시간순으로 하나씩 늘어놓는 것이 아니라 서버-브라우저가 TCP를 통해 수립한 채널별로 묶어서 보여줌</li>
	<li>하나의 도메인이 여러 채널을 열었다면 대역폭을 최대한 활용해 병렬처리하고 있다는 뜻
	<ul>
		<li>대부분의 브라우저들이 <a href="http://www.browserscope.org/?category=network&amp;v=top">호스트별 커넥션을 최대 6개</a>까지 사용하는데, 다음 그래프를 보면 확실히 알 수 있다...<br />
<img class="confluence-embedded-image confluence-external-resource" src="http://www.webpagetest.org/waterfall.png?type=connection&amp;mime=1&amp;cpu=0&amp;bw=0&amp;run=1&amp;cached=0&amp;test=140926_BZ_7AE" data-image-src="http://www.webpagetest.org/waterfall.png?type=connection&amp;mime=1&amp;cpu=0&amp;bw=0&amp;run=1&amp;cached=0&amp;test=140926_BZ_7AE"></li>
	</ul>
	</li>
	<li>커넥션 재사용률을 확인할 수 있다
	<ul>
		<li>커넥션별로 단 한번만 수행되는 네트워크 활동상 1-3단계는 가느다란 막대로 표시된다</li>
		<li>다운로드 시간은 큰 막대로 표시되며 흐린 색이 다운로드 시작시점까지 지연시간, 진한 색이 실제 다운로드 시간</li>
		<li>다운로드 막대의 색깔은 컨텐트 타입별로 다르다. (이미지 url에 &amp;mime=0 파라미터를 붙이면 Waterfall View의 기본 컬러코드를 사용할 수도 있다)</li>
	</ul>
	</li>
	<li>네트워크 레벨의 안티패턴을 쉽게 파악할 수 있다
	<ol>
		<li><strong>FBT가 길다</strong>
		<ul>
			<li>최초 응답의 다운로드가 시작되기까지 걸린 시간 (첫번째 HTTP 요청의 1-4단계를 더한 값)</li>
			<li>이 시간은 남아있는 모든 작업을 지연시키기 때문에 성능의 하한선을 설정하는 요소</li>
			<li>이 구간은 네트워크 레벨과 서버사이드 작업만이 존재하므로 FE 개선으로 시간을 단축시킬 수 없다</li>
			<li>보통 TTFB가 범인</li>
		</ul>
		</li>
		<li><strong>커넥션을 재사용하지 않고 신규 생성</strong>
		<ul>
			<li>Connection View에서 한 행에 요청이 하나씩밖에 없는 것</li>
			<li>각 서버의 keep-alive 설정 현황을 파악할 수 있다</li>
		</ul>
		</li>
		<li><strong>요청 취소</strong>
		<ul>
			<li>브라우저의 lookahead pre-parser가 예측하여 진행한 요청을 무효화하는 설정이 발견되는 경우</li>
			<li>base 태그를 사용하려면 가능한 한 문서의 최상단에 둘 것</li>
			<li>charset, x-ua-compatible 메타 태그를 사용해야 하는 경우 HTTP 응답 헤더에 동일한 값 설정</li>
			<li>더 자세한 설명은 <a href="http://blogs.msdn.com/b/ieinternals/archive/2011/07/18/optimal-html-head-ordering-to-avoid-parser-restarts-redownloads-and-improve-performance.aspx">Best Practice: Get your HEAD in order</a> 참고</li>
		</ul>
		</li>
		<li><strong>네트워크 공백</strong>
		<ul>
			<li>요청 사이의 간격이 너무 긴 경우</li>
			<li>이 구간의 대역폭 활용도는 낮고 CPU 점유율이 높다면 자바스크립트가 범인일 확률이 높다</li>
			<li>브라우저의 메인 프로세스가 장시간이 소요되는 프로세스 때문에 너무 바빠서 대기중인 다운로드를 진행할 수 없다는 뜻</li>
			<li>또는 연산비용이 높은 복잡한 마크업 구조도 용의자 (테이블 마크업으로 레이아웃을 만드는 경우 등)</li>
		</ul>
		</li>
	</ol>
	</li>
</ul>


<h3>Performance Review &gt; 6대 성능지표 채점</h3>

<h4>First Byte Time</h4>
<ul>
	<li>목표시간 = RTT * 3 + SSL</li>
	<li>점수 = 100 - (목표시간 - 실제소요시간) / 10</li>
	<li>즉 <strong>최초 HTTP 요청의 Initial Connection 소요시간의 3배수</strong> 이내로 집계되면 100점, 그 이상일 경우 10ms당 1점씩 깎임</li>
	<li>B 이상 받으려면 목표시간 + 200ms 이내여야 함</li>
</ul>


<h4>Keep-alive Enabled</h4>
<ul>
	<li>100점 = <strong>모든 host에 대해 최초 요청시에만 커넥션을 새로 생성</strong>하고 이후 모든 요청이 커넥션을 재사용</li>
	<li>커넥션 재사용 기대 건수 = 모든 요청 건수 - 도메인 개수</li>
	<li>점수 = 실제 커넥션 재사용 건수 / 커넥션 재사용 기대 건수</li>
	<li>B 이상 받으려면 기대 건수의 80% 이상 실제로 커넥션을 재사용해야 함</li>
</ul>


<h4>Compress Transfer</h4>
<ul>
	<li><strong>텍스트 기반의 리소스가 gzip 압축</strong> 상태로 서비스되는지 확인</li>
	<li>WPT가 모든 요청을 실제로 압축하여 용량을 측정한 후, 압축한 용량이 1,400bytes 이상이고 비압축 용량보다 10% 이상 작을 경우 점수 깎음</li>
	<li>점수 = gzip 압축된 리소스 용량 / 실제 용량</li>
</ul>


<h4>Compress Images</h4>
<ul>
	<li>WPT가 JPEG 이미지를 실제로 압축하여 용량을 측정한 후, 압축 용량이 비압축 용량보다 작으면 점수 깎음</li>
	<li><strong>progressive JPEG</strong> + 포토샵 'Save for Web' 모드에서 Quality=50으로 지정한 수준의 화질</li>
	<li>점수 = 최적화된 이미지 용량 / 실제 용량</li>
</ul>


<h4>Cache static content</h4>
<ul>
	<li>정적 리소스의 응답 헤더 중 <strong>Cache-Control:max-age</strong> 또는 <strong>Expires</strong> 필드를 검사해 리소스의 캐시 유효기간을 측정</li>
	<li>수명이 1주일 이상이면 100점, 1시간 이상이면 50점, 그 이하면 0점</li>
	<li>점수 = 모든 정적 리소스의 점수 / 모든 정적 리소스 건수 * 100점</li>
</ul>


<h4>Effective use of CDN</h4>
<ul>
	<li>정적 리소스를 서비스하는 도메인이 <a href="https://raw.githubusercontent.com/WPO-Foundation/webpagetest/master/agent/wpthook/cdn.h">WPT가 관리하고 있는 CDN 공급자 목록</a>에 포함되어 있는지 확인</li>
	<li>점수 = 알려진 CDN을 사용한 정적 리소스 건수 / 모든 정적 리소스 건수</li>
	<li>학점으로 주지 않고 80점 이상이면 통과, 아니면 낙제</li>
</ul>


<h3>Capture Video</h3>
<ul>
	<li><strong>&amp;iq=100</strong> 파라미터로 스크린샷 JPEG 이미지의 화질을 조정할 수 있다</li>
	<li><strong>&amp;continuousVideo=1</strong> 파라미터로 스크린샷을 연속 촬영하는 시간 정밀도를 보다 정교하게 조정할 수 있다
	<ul>
		<li>CPU 점유율이 높아져 테스트 결과에 악영향을 미치거나 테스트가 중단될 가능성이 있음</li>
	</ul>
	</li>
	<li>2건 이상의 테스트결과 필름스트립을 아래 위로 나란히 늘어놓고 비교할 수 있다
<table class="wysiwyg-macro" data-macro-name="code" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=ko_KR&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>http://www.webpagetest.org/video/compare.php?tests={id1},{id2}</pre></td></tr></table>
	<ul>
		<li>더 상세한 설정은 해당 페이지의 'Advanced customization options...' 참고</li>
		<li>시간축을 맞춘 상태로 Waterfall View 이미지도 포개줌</li>
		<li><a href="http://www.webpagetest.org/video/compare.php?tests=140918_ZG_84ce32a4c8459e28eca57449fc7226d1,140918_9X_facac83bfd8925b6d51b5900b13836e2">'전체사진' First View 비교</a></li>
		<li><a href="http://www.webpagetest.org/video/compare.php?tests=140918_ZG_84ce32a4c8459e28eca57449fc7226d1-c:1,140918_9X_facac83bfd8925b6d51b5900b13836e2-c:1">'전체사진' Repeat View 비교</a></li>
		<li><a href="http://www.webpagetest.org/video/compare.php?tests=140918_9X_facac83bfd8925b6d51b5900b13836e2,140918_XA_08139731ad87b6c4a4e4363782289a0f">'전체사진'과 '내 폴더' 비교</a></li>
	</ul>
	</li>
</ul>


<h3>Speed Index</h3>

<ul>
	<li>웹페이지 리소스 다운로드 구현방법이 다양해지면서 전통적인 지표인 Load Time 측정만으로는 실제 사용성을 파악하기 어려워져 WPT에서 자체 개발한 새로운 지표</li>
	<li>컨텐트가 그려지는 과정을 관찰해 로드 완료시점까지 <strong>렌더링되지 않고 비어있는 영역의 면적</strong>을 계산<br />
<img class="confluence-embedded-image confluence-external-resource confluence-content-image-border" src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1334422231485/using-webpagetest/metrics/speed-index/chart-line-small.png" data-image-src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1334422231485/using-webpagetest/metrics/speed-index/chart-line-small.png"><br />
<img class="confluence-embedded-image confluence-external-resource confluence-content-image-border" src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1334422278220/using-webpagetest/metrics/speed-index/chart-progress-a-small.png" data-image-src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1334422278220/using-webpagetest/metrics/speed-index/chart-progress-a-small.png"> <img class="confluence-embedded-image confluence-external-resource confluence-content-image-border" src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1334422264852/using-webpagetest/metrics/speed-index/chart-progress-b-small.png" data-image-src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1334422264852/using-webpagetest/metrics/speed-index/chart-progress-b-small.png"><br />
<img class="confluence-embedded-image confluence-external-resource confluence-content-image-border" src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1334422315127/using-webpagetest/metrics/speed-index/chart-index-a-small.png" data-image-src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1334422315127/using-webpagetest/metrics/speed-index/chart-index-a-small.png"> <img class="confluence-embedded-image confluence-external-resource confluence-content-image-border" src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1334422330956/using-webpagetest/metrics/speed-index/chart-index-b-small.png" data-image-src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1334422330956/using-webpagetest/metrics/speed-index/chart-index-b-small.png"><br />
<img class="confluence-embedded-image confluence-external-resource" src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1336574582211/using-webpagetest/metrics/speed-index/speedindexformula.png" data-image-src="https://sites.google.com/a/webpagetest.org/docs/_/rsrc/1336574582211/using-webpagetest/metrics/speed-index/speedindexformula.png"></li>
	<li>다운로드에 소요되는 전체시간이 동일하더라도 사용자에게 더 많은 컨텐트를 더 빨리 표시하는 페이지가 더 낮은/좋은 점수를 받는다</li>
	<li><a href="http://timkadlec.com/2014/01/fast-enough/#comment-1200946500">Paul Irish는 Speed Index 목표 점수를 1,000점 이하로 제시</a> - 최초 다운로드되는 14kb 이내에 ATF(Above the fold) 영역이 포함되게 하라고...</li>
	<li>'렌더링 완료 = 페이지 사용 가능'은 아니라는 사실에 주의할 것</li>
</ul>


<h3>API</h3>

<ul>
	<li>Webpagetest RESTful APIs
	<ul>
		<li>documentation - <a class="external-link" href="https://sites.google.com/a/webpagetest.org/docs/advanced-features/webpagetest-restful-apis" rel="nofollow">https://sites.google.com/a/webpagetest.org/docs/advanced-features/webpagetest-restful-apis</a></li>
		<li>퍼블릭 인스턴스로 자동화 테스트를 하려면 <a class="external-link" href="http://www.webpagetest.org/getkey.php" rel="nofollow">http://www.webpagetest.org/getkey.php</a> 에서 API 키를 발급받을 것 (1일 200페이지 한도)</li>
		<li>대량 테스트가 필요하다면 private instance를 직접 설치 (대량 테스트 관련 기능이 일부 추가 제공됨)</li>
	</ul>
	</li>
	<li>Node.js <a class="external-link" href="https://github.com/marcelduran/webpagetest-api" rel="nofollow">https://github.com/marcelduran/webpagetest-api</a>
	<ul>
		<li>CI 연동 기능 - 결과 항목별로 기대값을 지정해놓고 달성 여부에 따라 보고서를 작성하도록 할 수 있음</li>
	</ul>
	</li>
	<li>grunt-perfbudget <a class="external-link" href="https://github.com/tkadlec/grunt-perfbudget" rel="nofollow">https://github.com/tkadlec/grunt-perfbudget</a></li>
</ul>
