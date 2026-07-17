<p><!-- x-tinymce/html --></p>
<div class="ace-line ace-line old-record-id-doxcncDDc2Y5CgnhYW9lknj1Qkb">This document captures the decision criteria for choosing between direct model-provider APIs, a managed unified AI gateway, and a self-hosted routing layer. It is written as an evaluation note rather than a product ranking.</div>
<h2 class="heading-2 ace-line old-record-id-doxcnBpuAPrkbYTzPYDwQywZcbu">Problem statement</h2>
<div class="ace-line ace-line old-record-id-doxcn37vFpvfrza6SNvkHiOv0Gv">An application may begin with one provider and later add more models, fallback behavior, and separate billing accounts. If routing and usage logic are implemented independently in several services, the team can end up maintaining the same concerns in multiple places.</div>
<div class="ace-line ace-line old-record-id-doxcnzF7AsEmrEue5nzia2okSAb">A gateway can centralize those concerns, but it also adds another dependency to the request path. The goal is to use that layer only when it removes more complexity than it creates.</div>
<h2 class="heading-2 ace-line old-record-id-doxcnTap5H1o0MwQqHBSrdcHHKh">Options</h2>
<div>
<table class="ace-table" data-ace-table-col-widths="228;255;255"><colgroup><col width="228" /><col width="255" /><col width="255" /></colgroup>
<thead>
<tr>
<th colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnsG7KgprCTTnqdFMOg9lTe8">Option</div>
</th>
<th colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnl857UkM58fwJ6mLVY1d4dM">Fits when</div>
</th>
<th colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnjezrppkZXOIfclh3WEftEb">Main tradeoff</div>
</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnLT8Drsi1CY8RgiHZUck5Vg">Direct provider API</div>
</td>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnbG38H8HZxJXqdEK5oXsBHg">One provider or model family meets current requirements</div>
</td>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnKnGoFgkoPSqcqOsheBrDxc">Cross-provider routing remains application-owned</div>
</td>
</tr>
<tr>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnCvQMxL7pmzluwN1UBA81DY">Managed unified gateway</div>
</td>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnDNwI60ZPytXoZXazChVHJd">Multi-provider access, managed fallback, or consolidated billing is already required</div>
</td>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnly2G5nFdeFme6XlmBPshzg">Adds a third-party dependency to the request path</div>
</td>
</tr>
<tr>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnQ83tQRlGLW7gFWMFVLBzQc">Self-hosted routing layer</div>
</td>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnV65dppGYBPe5prQf32DSBc">Data-plane ownership and infrastructure control are required</div>
</td>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcn3AgYZEt4QIoDPfScqWjETe">Team owns deployment, upgrades, scaling, and uptime</div>
</td>
</tr>
<tr>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnQUNBUwwLSALkoy6gP5YmxM">Observability-oriented gateway</div>
</td>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnanpXKtg2bL1RTSlgzT2TAh">Request-level latency and usage visibility are product requirements</div>
</td>
<td colspan="1" rowspan="1">
<div class="ace-line ace-line old-record-id-doxcnQWGVOxcK8AqXzr8Cni6erD">Relevant features may depend on service tier</div>
</td>
</tr>
</tbody>
</table>
</div>
<h2 class="heading-2 ace-line old-record-id-doxcnGRHsXeis6ENsuF5fk54L1d">Evaluation criteria</h2>
<h3 class="heading-3 ace-line old-record-id-doxcnFgniP9UG07agWEcATKPL6c">1. Provider scope</h3>
<ul class="list-bullet1">
<li class="ace-line ace-line old-record-id-doxcndH2CkpaBbGr1xGNRSn2hvh" data-list="bullet">
<div>Number of providers used in production today</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnPC4SE0vgXQY9a2xwcSplcb" data-list="bullet">
<div>Need for cross-provider fallback</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnmYjRe2PWGHhT5HH9nM9z1b" data-list="bullet">
<div>Need to change providers without duplicating routing logic across services</div>
</li>
</ul>
<h3 class="heading-3 ace-line old-record-id-doxcnw1ZqlEXbiCjv2AXBif7xid">2. Operational ownership</h3>
<ul class="list-bullet1">
<li class="ace-line ace-line old-record-id-doxcnEa0bvkGEbYKrdWjhY1j4ee" data-list="bullet">
<div>Availability and latency requirements</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnVuGkO30K6TVl318hnAlxdf" data-list="bullet">
<div>Acceptable additional network dependency</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnqGxDdw7mXFO17fOuuSQ20d" data-list="bullet">
<div>Team capacity to operate a self-hosted control layer</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnuCqwpMdViroI4RY3xZlt5b" data-list="bullet">
<div>Failure behavior when the gateway or a model endpoint is unavailable</div>
</li>
</ul>
<h3 class="heading-3 ace-line old-record-id-doxcni5sD8eA2R4l62u0UkH1vyh">3. Billing and effective cost</h3>
<ul class="list-bullet1">
<li class="ace-line ace-line old-record-id-doxcnqNAwaWwPiyJoM31hUMQmAc" data-list="bullet">
<div>Deposit or processing fees</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnMQaj9A7iBXu3ZvfLuuuv8g" data-list="bullet">
<div>Per-model and per-route pricing</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnc3EVLao3LFUBvXaYTZKIGc" data-list="bullet">
<div>Whether fallback has a separate charge</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnQOm28ZBRqOw2PXcu3lGNFh" data-list="bullet">
<div>Effective cost for the team's actual traffic mix</div>
</li>
</ul>
<div class="ace-line ace-line old-record-id-doxcnDzDV4ABXM8XoBZ84FQ9Unh">Example: a 5% fee on a $1,000 deposit leaves $950 available for inference. Current fees must be verified with each provider before using this calculation in a decision.</div>
<h3 class="heading-3 ace-line old-record-id-doxcnpTyozrerADOKWzGpHimQph">4. Usage visibility</h3>
<ul class="list-bullet1">
<li class="ace-line ace-line old-record-id-doxcnuz87f6jHQnXbK7dBS0kx9g" data-list="bullet">
<div>Ability to attribute usage to a service or project</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnr4i36XMqe5hUl9IBBUNcq8" data-list="bullet">
<div>Latency and uptime information required by the application</div>
</li>
<li class="ace-line ace-line old-record-id-doxcns3ImGbKUZWQNX9rcqN9zne" data-list="bullet">
<div>Whether existing provider reporting already meets the need</div>
</li>
</ul>
<h2 class="heading-2 ace-line old-record-id-doxcnrpW3ceg1ZLfx8kyUqGfYac">Products referenced in the source</h2>
<h3 class="heading-3 ace-line old-record-id-doxcnnoc0Gi7M77KFWx7Zbxll8c">GPTProto</h3>
<div class="ace-line ace-line old-record-id-doxcn89fHJ0mh03bEzN4WL19TIf">The source presents <a href="https://gptproto.com/">GPTProto</a> as a managed, usage-based gateway with multi-model access, a unified balance, and fallback routing. It claims:</div>
<ul class="list-bullet1">
<li class="ace-line ace-line old-record-id-doxcnB3PKttpfSX4qpyzvIGKxgb" data-list="bullet">
<div>No processing charge on deposits</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnwlBIuA6JCsM7NFEkvYMzxc" data-list="bullet">
<div>Fallback routing at no additional charge</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnYivPirDvPn8uNDNiNEavFc" data-list="bullet">
<div>Pricing 30-50% below direct provider rates on selected routes</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnIwz0wcSwK83cRfE6NVHzpT" data-list="bullet">
<div>OpenAI-compatible API format</div>
</li>
</ul>
<div class="ace-line ace-line old-record-id-doxcnQA1FIJHpOadYUfgmr9hEnD">These statements require validation against current product documentation and a representative workload.</div>
<h3 class="heading-3 ace-line old-record-id-doxcnt3kNWFjNAOlPcTdUDVwiSD">LiteLLM</h3>
<div class="ace-line ace-line old-record-id-doxcnhbztWZQAYQZXMlgwigNhsg">The source presents LiteLLM as a self-hosted control layer. It fits teams that need to keep the routing layer in their own infrastructure and accept responsibility for deployment, upgrades, scaling, and uptime.</div>
<h3 class="heading-3 ace-line old-record-id-doxcnWnIxNfEQeuS1h3k4ATt4Kg">Portkey</h3>
<div class="ace-line ace-line old-record-id-doxcnFEAjuBsyyq4EKCw08nJSng">The source presents Portkey as an observability- and routing-oriented option, with emphasis on latency, uptime, request visibility, and caching. Current plan boundaries and feature availability should be verified.</div>
<h2 class="heading-2 ace-line old-record-id-doxcnuONSJPXa960aBEu4Mtizqe">Decision rules</h2>
<div class="ace-line ace-line old-record-id-doxcnRc4NrfmIReKOdvVRWxHY1b">Choose a direct provider API when:</div>
<ul class="list-bullet1">
<li class="ace-line ace-line old-record-id-doxcnDKw3xxyGLK17s3uut9UX0c" data-list="bullet">
<div>One provider meets the application's model and reliability requirements.</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnRNYhjoSKyvfy3HN1faGqMd" data-list="bullet">
<div>Cross-provider fallback is not required.</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnck5jd8s6zEVMwALuYI9D2r" data-list="bullet">
<div>Existing billing and usage records are sufficient.</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnGGxxtzNdTAtxzt92XwDenf" data-list="bullet">
<div>The additional gateway dependency would not remove meaningful complexity.</div>
</li>
</ul>
<div class="ace-line ace-line old-record-id-doxcnr1qFWHFYNJPPRXeHQh9Wnc">Evaluate a managed gateway when:</div>
<ul class="list-bullet1">
<li class="ace-line ace-line old-record-id-doxcnG9PrXz4ajmO6gJFqLsWdXe" data-list="bullet">
<div>Multiple providers are already used in production.</div>
</li>
<li class="ace-line ace-line old-record-id-doxcn0yXoTUjHCwZK0aKDgj4AzN" data-list="bullet">
<div>Fallback and provider selection are duplicated across services.</div>
</li>
<li class="ace-line ace-line old-record-id-doxcn0cKwIWChAzah0iVNy9z27b" data-list="bullet">
<div>Consolidated access or billing would simplify operations.</div>
</li>
</ul>
<div class="ace-line ace-line old-record-id-doxcnTwrlFagnSAcP5tsQnMquEf">Evaluate a self-hosted layer when:</div>
<ul class="list-bullet1">
<li class="ace-line ace-line old-record-id-doxcnvYwe3bcdpJRpBd4Qai1wYf" data-list="bullet">
<div>Infrastructure or policy requires data-plane ownership.</div>
</li>
<li class="ace-line ace-line old-record-id-doxcnexjKvBTajozW3l0Ey7jlL8" data-list="bullet">
<div>The team has capacity to operate the routing layer reliably.</div>
</li>
</ul>