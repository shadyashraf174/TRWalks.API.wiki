
<html>
<body>
<!--StartFragment--><h1><strong>Understanding REST for TRWalks API</strong></h1>
<p>This document provides an overview of the RESTful architecture and HTTP verbs for TRWalks, a web API built using <a href="http://ASP.NET">ASP.NET</a> Core.</p>
<hr>
<h2><strong>What is REST?</strong></h2>
<p>REST (Representational State Transfer) is an architectural style for building web services. It provides principles for designing and interacting with resources through a web service.</p>
<h3>Key Features of REST:</h3>
<ol>
<li><strong>Resource-Oriented</strong>:
<ul>
<li>Resources represent entities that can be identified and manipulated.</li>
<li>Resources are accessed using <strong>URLs (Uniform Resource Locators)</strong>.</li>
</ul>
</li>
<li><strong>Stateless Client-Server Model</strong>:
<ul>
<li>Each client request should contain all the necessary information.</li>
<li>The server does not store any client state between requests, ensuring scalability.</li>
</ul>
</li>
<li><strong>HTTP Verbs</strong>:
<ul>
<li>Actions on resources are defined using HTTP verbs like <code>GET</code>, <code>POST</code>, <code>PUT</code>, and <code>DELETE</code>.</li>
</ul>
</li>
<li><strong>Scalability</strong>:
<ul>
<li>REST enables the creation of scalable systems by simplifying interaction between clients and servers.</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>Using HTTP Verbs in TRWalks API</strong></h2>
<h3>Commonly Used HTTP Verbs:</h3>

HTTP Verb | Action | Use Case
-- | -- | --
GET | Retrieve resource(s) | Fetch all or specific resources.
POST | Create a resource | Add a new resource to the system.
PUT | Update a resource | Modify an existing resource.
DELETE | Delete a resource | Remove a specific resource.


<h3>Usage in TRWalks API:</h3>
<ol>
<li>
<p><strong>Retrieve All Data (<code>GET</code>)</strong>:</p>
<ul>
<li>
<p><strong>URL</strong>: <code>/api/locations</code></p>
</li>
<li>
<p><strong>Action</strong>: Fetches a list of all locations in Tomsk, Russia.</p>
</li>
<li>
<p>Example:</p>
<pre><code>GET &lt;http://trwalks.com/api/locations&gt;

</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>Retrieve Specific Data (<code>GET</code>)</strong>:</p>
<ul>
<li>
<p><strong>URL</strong>: <code>/api/locations/{id}</code></p>
</li>
<li>
<p><strong>Action</strong>: Fetches details of a location by its unique identifier.</p>
</li>
<li>
<p>Example:</p>
<pre><code>GET &lt;http://trwalks.com/api/locations/123&gt;

</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>Create a New Resource (<code>POST</code>)</strong>:</p>
<ul>
<li>
<p><strong>URL</strong>: <code>/api/locations</code></p>
</li>
<li>
<p><strong>Action</strong>: Adds a new walking route or landmark in Tomsk.</p>
</li>
<li>
<p>Example:</p>
<pre><code>POST &lt;http://trwalks.com/api/locations&gt;
Body: {
  &quot;name&quot;: &quot;Lenin Square&quot;,
  &quot;description&quot;: &quot;Historic landmark in Tomsk city center.&quot;,
  &quot;coordinates&quot;: &quot;56.488, 84.952&quot;
}

</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>Update an Existing Resource (<code>PUT</code>)</strong>:</p>
<ul>
<li>
<p><strong>URL</strong>: <code>/api/locations/{id}</code></p>
</li>
<li>
<p><strong>Action</strong>: Updates details of a specific location.</p>
</li>
<li>
<p>Example:</p>
<pre><code>PUT &lt;http://trwalks.com/api/locations/123&gt;
Body: {
  &quot;name&quot;: &quot;Updated Name&quot;,
  &quot;description&quot;: &quot;Updated description.&quot;,
  &quot;coordinates&quot;: &quot;56.490, 84.954&quot;
}

</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>Delete a Resource (<code>DELETE</code>)</strong>:</p>
<ul>
<li>
<p><strong>URL</strong>: <code>/api/locations/{id}</code></p>
</li>
<li>
<p><strong>Action</strong>: Deletes a specific location from the system.</p>
</li>
<li>
<p>Example:</p>
<pre><code>DELETE &lt;http://trwalks.com/api/locations/123&gt;

</code></pre>
</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>Benefits of RESTful APIs in TRWalks</strong></h2>
<ol>
<li><strong>Scalability</strong>: Statelessness enables the server to handle multiple concurrent requests.</li>
<li><strong>Flexibility</strong>: Independent development of client and server.</li>
<li><strong>Standardized Communication</strong>: HTTP-based actions ensure predictable and universal behavior.</li>
</ol>


