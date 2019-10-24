 By default, E2Guardian does no IP, URL, or domain blocking -- only content filtering.  If you want E2Guardian to block everything by default (blanket blocking) and only allow specific things, then you will need to make the following changes in `/app/e2guardian/configure/examplef1.story`:
* Find the section that looks like this:
 
    <pre># To create blanket block for http
  # uncomment next line and one condition line.
  # uncomment next line and one condition line.
  #function(checkblanketblock)
  #if(true,,502) return setblock # = ** total blanket
  #if(siteisip,,505) return setblock # = *ip ip blanket</pre>
   
  * And change it to this:

      <pre># To create blanket block for http
    # uncomment next line and one condition line.
    # uncomment next line and one condition line.
    function(checkblanketblock)
    if(true,,502) return setblock
    #if(siteisip,,505) return setblock # = *ip ip blanket</pre>
   
* Then find the section that looks like this:
    <pre># To create blanket block for SSL
  # uncomment next line and one condition line.
  #function(sslcheckblanketblock)
  #if(true,,506) return setblock # = **s total blanket
  #if(siteisip,,507) return setblock # = **ips ip blanket</pre>
     
  * And change it to this:
      <pre># To create blanket block for SSL
    # uncomment next line and one condition line.
    function(sslcheckblanketblock)
    if(true,,506) return setblock
    #if(siteisip,,507) return setblock # = **ips ip blanket</pre>